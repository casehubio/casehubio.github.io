---
layout: post
title: "The @Transactional That Wasn't"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [cdi, quarkus, reliability, work-adapter, cloudevents]
series: issue-1396-work-adapter-reliability
---

# The @Transactional That Wasn't

Six classes in the work-adapter module had `@Transactional` on their methods and nobody noticed it did nothing.

The pattern looked reasonable: `EngineAdapterBeans` produced them via `@Produces` methods, CDI injected their dependencies, and the annotations sat on the methods like they owned the place. The problem is that Quarkus Arc intercepts annotations only on CDI-managed beans — not on plain objects returned from producer methods. Every `@Transactional` on `HumanTaskScheduleHandler`, `PlanItemCompletionApplier`, and four others was decoration. The transactional boundary depended entirely on the caller, which sometimes had its own `@Transactional` and sometimes didn't.

The fix was structural: convert all six from `@Produces` POJOs to proper `@ApplicationScoped` beans with `@Inject` constructors. This also eliminated the `Consumer<T>` lambda indirection — where `EngineAdapterBeans` previously wired `eventDispatcher::dispatch` and `planItemStateChangedEvents::fireAsync` as constructor arguments, the beans now inject `EventDispatcher` and `Event<T>` directly.

![CDI conversion and group routing fix](images/cdi-conversion-before-after.svg)

The CDI conversion was the prerequisite for everything else in the reliability issue. Three other fixes landed on top of it.

**Terminal case guard.** `PlanItemCompletionApplier.apply()` had no case-state check. A human task completed after the case was already CANCELLED or FAULTED would write its output mapping into the finished case's context and fire `CONTEXT_CHANGED` on a terminal case. The fix checks `instance.getState().isTerminal()` before any mutation and returns early. The method now returns a `CompletionResult` enum instead of void — `APPLIED`, `NOT_FOUND`, `ALREADY_TERMINAL`, `CASE_TERMINAL`, `VALIDATION_FAILED` — so callers can distinguish outcomes. The recovery service was logging "recovered" even when nothing was actually applied; it now checks the return value.

**Quorum gate routing.** `WorkItemLifecycleAdapter.onWorkItemGroupLifecycle` parsed the caller reference and checked `instanceof PlanItemRef`. If it was a `GateRef` — which it is for quorum action gates — the method returned silently. `ActionGateCompletionApplier.applyGroupCompletion` existed with the right logic but had exactly zero callers. The fix adds the `GateRef` branch before the `PlanItemRef` check.

**Missing tenancy on human task creation.** `HumanTaskScheduleHandler` built its `WorkItemCreateRequest` without `.tenancyId()`. The judgment and gate schedulers both set it. The resulting tenant depended on whatever the creator's default happened to be, which in the in-memory store meant the work item ended up scoped to `DEFAULT_TENANT_ID` regardless of the actual case tenant. The fix is a one-liner — but finding it required tracing through CDI alternative resolution across three modules to understand why the in-memory store's `scanAll()` suddenly returned empty when the field was set correctly.

## Three Layers of Defence

With the CDI wiring fixed, the question shifted from "does `@Transactional` fire?" to "what happens when things go wrong at runtime?" A plan item stuck permanently in DELEGATED is the worst outcome — invisible to the case engine, never resolved, never cleaned up.

The original plan called for adding a `dispatchAttempts` field to `PlanItemSaveRequest` and `PlanItemRecord`. Both are Java records with 20+ fields, used across 29 call sites. Adding a field to track retries would have touched every constructor call in every module that creates these records — for a counter that's only read in one handler. Instead, `incrementDispatchAttempts` went on the `PlanItemStore` SPI as a `default` method returning 0. The in-memory implementation tracks it in a `ConcurrentHashMap<String, AtomicInteger>`. The JPA implementations use an `UPDATE ... SET dispatchAttempts = dispatchAttempts + 1` query on a new column. Same durability, zero blast radius on callers.

![Reliability defence layers](images/reliability-defense-layers.svg)

**Layer 1: Bounded dispatch retries.** When `workItemCreator.create()` fails, the handler increments the persistent counter. Below three attempts, the plan item reverts to PENDING for re-dispatch. At three, it's faulted permanently — no infinite loop. If the create succeeds but the subsequent `planItemStore.save()` fails, a compensation path cancels the orphaned WorkItem via `WorkItemLifecycle.cancel()` before re-throwing. Both `HumanTaskScheduleHandler` and `JudgmentWorkItemScheduler` share this pattern.

**Layer 2: Periodic reconciliation.** `HumanTaskRecoveryService` already ran at startup via `StartupRecoveryParticipant`, scanning all DELEGATED plan items and applying any terminal WorkItem completions that were missed. The gap was that it only ran once. Adding `@Scheduled(every = "${casehub.work.reconciliation.interval:PT5M}")` turns it into a periodic sweep. Each item is wrapped in its own try/catch — one failure doesn't abort the scan.

**Layer 3: Terminal case cancellation.** `TerminalCaseWorkItemCanceller` observes `CaseLifecycleEvent`. When a case reaches COMPLETED, FAULTED, CANCELLED, or COMPENSATED, it queries `CrossTenantPlanItemStore` for any DELEGATED plan items still outstanding, cancels their active WorkItems through the SPI, and marks the plan items CANCELLED. The case is done; its orphans shouldn't linger.

## The CloudEvent Path

The CloudEvent schedulers had the opposite ordering problem: they emitted the event *before* persisting the DELEGATED status. A crash between emit and save meant the external work system received the event and created a WorkItem, but the engine had no record of it. Reversing to save-then-emit is the standard outbox pattern — if the save fails, the event never fires. If the emit fails, the reconciler picks up the DELEGATED item on its next sweep.

The CloudEvent IDs were `UUID.randomUUID()`. On retry or duplicate delivery, the consumer had no way to deduplicate. Deriving the ID from the callerRef via `UUID.nameUUIDFromBytes` makes it deterministic — same plan item always produces the same CloudEvent ID.

On the consumer side, `WorkItemLifecycleCloudEventConsumer` had no tenant verification for plan item or judgment completions. Gate completions checked the tenant; the other two didn't. A cross-tenant completion event would apply to the wrong case's context without anyone noticing. The fix adds `CrossTenantCaseInstanceRepository.findByUuid()` to verify the event's tenancyId against the case's actual tenant before applying any completion. All three ref types — plan items, judgments, and gates — now go through the same verification. Applier calls are wrapped in a bounded retry with incremental backoff.

The same terminal case guard that protects the work-adapter's `PlanItemCompletionApplier` now also protects the planning-core version — the one reached via the CloudEvent consumer path. Late completions on terminal cases are rejected regardless of which path they arrive through.
