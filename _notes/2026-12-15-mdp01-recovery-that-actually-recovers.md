---
layout: post
title: "Recovery That Actually Recovers"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [recovery, startup, persistence, robustness-audit, side-effects]
series: issue-1393-case-rehydration
---

# Recovery That Actually Recovers

[Continued from [Eight Paths to Load a Case](2026-12-14-mdp02-eight-paths-to-load-a-case.md)]

The integration tests for case rehydration caught something the unit tests never could: the `propagation_context` column in `CaseInstanceEntity` was never written to. The column existed. The JPA entity had the field. The mapper read it on load. But `save()`, `update()`, and `updateStateAndAppendEvent()` in both Hibernate and Spring JPA implementations simply never copied `rawPropagationContextJson` back to the entity. Every PropagationContext ever created lived in memory and died on restart.

The fix was four lines per repository implementation — `entity.propagationContext = instance.getRawPropagationContextJson()` in each write path. The same gap existed for `contextSnapshot` in `save()`. Both were added to both Hibernate and Spring.

The integration tests use the JPA restart harness with H2: create a case with context, PropagationContext, and GOAL_REACHED events, call `simulator.simulateRestart()`, then verify everything comes back. Seven tests cover the full surface — context snapshot, PropagationContext attributes, child budget derivation from deadline (the DSL-F-13 regression), reachedGoalNames from EventLog, labels, types, and loader.require() after restart.

## Six ways startup recovery was broken

The robustness audit's F13 finding read like a list of everything that could go wrong with recovery, and all of it was happening. Claude and I worked through the audit findings and built the fix for each.

![Startup ordering before and after, plus side-effect classification](images/startup-recovery-ordering.svg)

**Definitions loaded after recovery.** YAML case definitions registered at default priority (~2500), but worker recovery ran at priority 22. Any recovered worker that needed its `CaseDefinition` for binding lookup got "definition not found." I added an `EarlyDefinitionBootstrap` that fires at priority 15 — it scans the same classpath paths as the platform's `ClasspathBootstrap` and calls `CaseYamlRegistrar.register()` directly. The platform bootstrap fires later and is a no-op for already-registered definitions.

**Crashed workers silently skipped.** The old code treated any event after WORKER_SCHEDULED as "progressed" — including WORKER_EXECUTION_STARTED. A worker that crashed mid-execution was silently dropped. The fix distinguishes between in-progress (STARTED without a later COMPLETED/FAILED) and actually finished. In-progress workers get classified by the binding's `SideEffectClassification`: IDEMPOTENT workers are rescheduled, NON_IDEMPOTENT ones fault the case. UNKNOWN uses a configurable default.

`SideEffectClassification` already existed on every `Binding` — it was added for the error classifier and had been sitting unused by recovery.

**Unbounded global query.** `findByTypes(RELEVANT_RECOVERY_EVENTS)` loaded every scheduling event for every case across every tenant, ever. I replaced it with per-case queries: load non-terminal cases via `findNonTerminal()`, then `findByCaseAndTypes()` for each. The N+1 is fine — non-terminal case count at restart is bounded and typically small.

**No case-state filter.** A cancelled case's pending workers got rescheduled. Now only RUNNING and WAITING cases are recovered.

**Broken timeout.** The 60-second timeout sat inside `try-with-resources` on the executor. `close()` waits for the submitted task. The timeout fired, logged a warning, then `close()` blocked until recovery finished anyway. Replaced with explicit `shutdownNow()` in a `finally` block.

**No case re-evaluation at boot.** Non-terminal cases were only re-evaluated during `simulateRestart()` in tests. Added `CaseRecoveryStartup` at priority 160 that delegates to the existing `CaseRecoveryParticipant` — which already does full rehydration and evaluation submission.

## What the reviewer caught

Claude's code review found two bugs I'd missed. The fault mutation hardcoded `CaseStatus.RUNNING` as the expected old status — a WAITING case with a crashed non-idempotent worker would silently fail to transition. And the Spring JPA `CrossTenantCaseInstanceRepository` didn't override `findNonTerminal()` — the default returned an empty list, meaning Spring deployments would silently skip all recovery. Both were silent, both were real.

The persistence gap and the startup ordering are connected. Without the PropagationContext persistence fix, the loader's rehydration would restore context but leave PropagationContext null — which is what the audit's F10 finding described. Without the definition ordering fix, the side-effect classification can't look up the binding. The two issues form a dependency chain: persistence must work before rehydration works before classification works before recovery works.
