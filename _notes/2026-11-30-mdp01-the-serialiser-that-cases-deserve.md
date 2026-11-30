---
layout: post
title: "The serialiser that cases deserve"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [architecture, robustness, concurrency, serialisation]
series: issue-1379-case-must-never-hang
---

# The serialiser that cases deserve

A case that hangs silently is worse than a case that crashes. A crash gives you a stack trace, a log line, something to investigate. A hang gives you nothing — the case sits in RUNNING forever, no fault recorded, no signal to anyone waiting, no way to know it failed without polling every case in the system.

The robustness audit catalogued about 200 findings across 130k lines of engine source. They look diverse — a race condition here, a missing null check there, a catch-and-log that swallows a critical failure. But they reduce to five structural causes. Two of them account for most of the "silent hang" class:

**Handler failures are logged, not handled.** Most engine handlers wrap their body in `catch (Exception) { LOG.error }`. The event bus is at-most-once. Any exception after a worker finishes leaves the case RUNNING forever — no fault, no retry, no signal to waiters.

**Per-case mutations are not serialised.** Only binding evaluation goes through `CaseEvaluationSerializer`. Completions, status changes, milestones, gates, timeouts, and signals all run concurrently against one shared mutable `CaseInstance`. Late worker results apply to finished cases. Terminal states get overwritten. Timed-out workers are never cancelled.

The fix for these is not independent. The serialiser scope constrains the failure policy, attempt identity depends on what the serialiser guarantees, and restart recovery depends on what the serialiser persists. So we designed them together.

## One gateway for all mutations

The existing `CaseEvaluationSerializer` has the right concurrency model — a `ConcurrentHashMap` of per-case gates, each with a drain loop that processes one mutation at a time. It just covers too narrow a scope. The design widens it to accept every per-case mutation through a single `submit(CaseMutation)` entry point.

`CaseMutation` is a sealed interface with six record types — Evaluation, Completion, StatusChange, Timeout, SignalApply, GateResolution. Each carries the case ID, tenancy ID, and a handler lambda. The serialiser does an exhaustive switch on the mutation type, applying type-specific validation before running the handler:

- Completions and timeouts carry an `attemptId`. The serialiser checks it against the current attempt for that binding. Stale completions — from superseded dispatches or timed-out workers — get logged to EventLog as `WORKER_COMPLETION_STALE` and discarded.
- Status changes carry an `expectedOldStatus` for compare-and-set assertion. Under serial execution, this is defence-in-depth — the gate's cached status is authoritative.
- Terminal cases reject all further mutations except terminal status changes.

The sealed interface means adding a new mutation type forces you to handle it in the serialiser's switch. The compiler catches what code review misses.

## Three tiers of failure

The catch-and-log pattern exists because not all failures warrant faulting the case. Recording a personality signal to the experience recorder is not the same as failing to persist the case context. The design splits each handler into a core section — mutation, state transition, event log — that faults on failure, and an observer section — ledger, experience signals, personality recording — that logs a warning and continues.

The serialiser enforces this at the `Consumer` boundary with a three-tier taxonomy:

| Exception | Action |
|-----------|--------|
| `CaseTerminatedException` | Discard — a concurrent terminal race, not a bug |
| Transient infrastructure (DB timeout, connection refused) | In-memory retry with exponential backoff; on exhaustion → fault |
| Everything else | Fault the case, release all trackers |

The core/observer split itself is a handler convention, not something the serialiser can enforce mechanically. If a handler wraps a core operation in its own try-catch and swallows the error, the serialiser has no way to detect it. That's a code review concern, not an architecture concern. The serialiser's job is ensuring that exceptions which do escape the handler are classified correctly.

## Attempt identity

Each dispatch generates a UUID `attemptId`, stored in the EventLog and the scheduler's job data. When the worker completes, the event carries the attempt ID back. The serialiser's gate tracks current attempts per binding. This closes several gaps at once: timed-out workers whose completions arrive late, superseded dispatches where a reroute fired a new worker before the old one finished, and cases that reach terminal state while workers are still running.

`WorkerExecutionManager` gains a `cancel(caseId, bindingName, attemptId)` method. On terminal transitions, the serialiser iterates the gate's current attempts and cancels each one. Quartz interrupts the job; db-scheduler removes the execution. The stale-completion handling remains the safety net — cancellation is best-effort, but the serialiser guarantees that stale completions are never applied.

## One way to load a case

The audit found at least four code paths that build a `CaseInstance` from the repository, each restoring a different subset of fields. After a restart under JPA, some cases have no context, some have no propagation context, some have stale snapshots. `CaseInstanceLoader` replaces all of them with a single `load(UUID, String)` that checks the cache first, falls back to DB, and fully rehydrates every field. All handlers use `loader.require()` — they never touch the cache or repository directly.

A shared `CaseInstanceMapper` consolidates four divergent `fromEntity()` methods into one. PropagationContext gets a new column on the entity. Context durability uses snapshot-per-mutation — every context-mutating operation updates the persisted snapshot in the same transaction as the event log append. After restart, the snapshot is the truth. No replay needed.

## What's landed

The design went through nine decisions and two formal reviews (decision review + spec review, six rounds total). The implementation plan had 15 tasks across five batches — all complete.

**Foundation** — the sealed `CaseMutation` and `MutationResult` interfaces, `CaseMutationSubmitter` SPI, `CaseNotFoundException`, `CaseInstanceCache.remove()`, `WorkerExecutionManager.cancel()`, `CaseHubEventType.WORKER_COMPLETION_STALE`, and the `WorkflowExecutionCompleted.attemptId` breaking change with all callers migrated.

**Loader** — `CaseInstanceMapper` extracting four divergent mapping paths into one shared mapper, PropagationContext entity column, and `CaseInstanceLoader` with cache-first loading and full rehydration.

**Serialiser** — `TerminalCleanupCoordinator` extracted from `CaseStatusChangedHandler`, consolidating 22 terminal cleanup operations behind individual try-catch boundaries. The handler dropped from 26 injected dependencies to 6. Then `CaseEvaluationSerializer` itself — now implementing `CaseMutationSubmitter` with the full pre-validation pipeline (attempt staleness, CAS assertion, terminal rejection), the error taxonomy (`CaseTerminatedException` → discard, everything else → fault), and `faultCase()` running inside the serial context. The legacy `submit(UUID, Runnable, UUID)` path coexists with the new `submit(CaseMutation)` — both share the same gate and drain loop, so no mutation can bypass serialisation regardless of which API the caller uses.

**Handlers** — every handler now submits through the serialiser. `WorkflowExecutionCompletedHandler` was the largest migration — the 200-line `handle()` method restructured into a core path (context output, event log, resumption) that faults on failure, and an observer section (personality signals, experience recording, compliance, goal tracking) where each call gets its own try-catch. `CaseStartedEventHandler` submits `StatusChange(STARTING, RUNNING)` — if the transition fails, the case faults instead of sitting in STARTING forever. `CaseTimeoutEnforcer` submits `Timeout` through the serialiser, so the pre-validation rejects timeouts for already-terminal cases. `CaseStatusChangedHandler` became observer-only after the cleanup extraction — it fires lifecycle events and outcome observers but submits no mutations.

**Recovery** — `cancel()` implemented on all three `WorkerExecutionManager` backends: Quartz iterates the case's job group and deletes each job, db-scheduler tracks instance IDs at submit time and cancels by ID, the composite delegates to all backends. `CaseRecoveryParticipant` runs at startup priority 50 — scans the database for non-terminal cases, reconstructs the serialiser's attempt map from `WORKER_SCHEDULED` EventLog metadata, and kicks evaluation to resume processing. Context snapshots are durable: the serialiser persists the case context after every successful mutation handler, so worker output survives restart without EventLog replay.

![Mutation flow through the widened serialiser](images/2026-11-30-mutation-flow.svg)
