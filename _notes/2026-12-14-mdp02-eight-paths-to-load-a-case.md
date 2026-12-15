---
layout: post
title: "Eight Paths to Load a Case"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [rehydration, persistence, jpa, robustness-audit]
series: issue-1393-case-rehydration
---

# Eight Paths to Load a Case

The robustness audit found that at least eight code paths build a `CaseInstance` from the repository. Each one restores a different subset of the model. After a JPA restart, what you get depends on who loaded the case first — and most of them get it wrong.

The worst offender: `unfault()` loads a case from the cross-tenant repository, sets its state to RUNNING, and puts it in the cache. That cache entry has no `CaseContext`, no `PropagationContext`, no `reachedGoalNames`. Every handler that touches it afterwards NPEs. The in-memory test suite never catches this because the in-memory repository returns live objects — the same object the cache holds. Under JPA, you get a fresh copy with half its fields missing.

![Case instance loading before and after the rehydration work](images/rehydration-before-after.svg)

The fix was designed in the #1386 serialisation architecture spec: one `CaseInstanceLoader` with a single `rehydrate()` method that every code path goes through. The spec delivered the skeleton — the class existed, the `CaseInstanceMapper` mapped all entity fields, the cache had `remove()`. But `rehydrate()` was a stub with a comment saying "will be added when PropagationContext persistence is fully wired."

We wired it. The loader's `rehydrate()` now does three things:

**Context recovery** via the existing `CaseContextRecoveryStrategy`, which deserializes the persisted JSON snapshot. With snapshot-per-mutation already in place from #1386, the snapshot is current — every context-mutating operation updates it in the same transaction as the event log append.

**PropagationContext deserialization** from the raw JSON column that #1386 added to `CaseInstanceEntity`. The JSON carries `traceId`, `inheritedAttributes`, `deadline`, and `remainingBudget`. Straightforward Jackson deserialization, except for a budget bug that's been there since the original `PropagationContext` was written.

The bug: `createChild()` computes the child budget as `remainingBudget - (now - createdAt)`. But `createdAt` is set to `Instant.now()` in the constructor — including when called from `fromStorage()`. After a restore, `createdAt` resets to now, elapsed time is near zero, and the child gets the full original budget back. A 10-minute budget set at T0, restored at T0+9, produces a child with ~10 minutes remaining instead of ~1. The fix: derive from `deadline`, which is absolute and doesn't drift.

**Goal name reconstruction** from `GOAL_REACHED` events in the EventLog. The `reachedGoalNames` set on `CaseInstance` was added in #1392 to deduplicate goal-reached events — without it, every evaluation that finds a true goal condition re-fires `GOAL_REACHED`. After restart the set is empty, so all goals fire again. The EventLog already has these records; `rehydrate()` queries them and repopulates the set.

The loader is exposed as an SPI in `common-core` so that modules like `work-adapter` and `resilience-core` can inject it without depending on `runtime-core`. Seven callers migrated: `loadOrRestoreCaseInstance`, `unfault`, `requireInstance`, both `PlanItemCompletionApplier` variants, `WorkItemLifecycleAdapter`, `DeadLetterReplayService`, and `QhorusMessageSignalBridge`. Each one was doing its own partial loading — now they call `loader.load(caseId, tenancyId)` and get a fully hydrated instance, or `loader.require()` and get a `CaseNotFoundException` instead of an NPE.

The cross-tenant callers (DLQ replay, unfault, the Qhorus bridge) pass `null` as `tenancyId`. The loader falls back to `CrossTenantCaseInstanceRepository.findByUuid()` and extracts the tenancy from the entity. One lookup, full rehydration, atomic cache insertion via `computeIfAbsent` to prevent race-condition double-loads.

After migration, only two things write to the cache: the loader on a miss, and `buildInstance()` on creation. Code review caught three additional bypass callers that weren't in the original migration list — `signal()`, `validateTenancy()`, and `SubCaseCompletionService`. Those are filed for follow-up.

The integration tests that verify all this under JPA — cases surviving a simulated restart with full context, correct budget, deduplicated goals — are next.
