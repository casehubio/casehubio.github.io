---
layout: post
title: "Eleven Handlers, One Protocol"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, state-machine, robustness, refactoring]
series: issue-1390-planning-robustness
---

# Eleven Handlers, One Protocol

The [previous entry](2026-12-13-mdp01-thirteen-symptoms-one-cause.md) mapped the structural flaw: eleven handlers, each performing its own subset of post-transition effects, each with its own bugs. The transition service was designed and tested. This session did the migration — making every handler delegate to it.

## The mechanical pattern

Each handler shrank to the same shape: find the PlanItem, determine what transition should happen, call `transitionService.transition()`. All the post-transition logic — CAS, persist, state event, adaptation, compound eval, CONTEXT_CHANGED — moved out. The effect matrix inside the service determines what fires based on the target status and disposition. The handler no longer decides.

![Handler migration: unique snowflakes to uniform delegation](images/handler-migration-pattern.svg)

The numbers tell the story. 479 lines of scattered protocol logic became 287 lines. The reduction isn't the point — the consolidation is. Those 479 lines were eleven slightly different implementations of the same protocol. Some had try/catch around adaptation. Some didn't. Some ran compound eval. Some forgot. The transition service encodes the protocol once; a bug in the protocol is fixed in one place.

## The tricky ones

Most handlers followed the pattern mechanically. Three didn't.

`PlanItemCompletionApplier` applies output mapping from judgment and human task resolutions to the case context. The original code ran output mapping *after* the CAS but *before* CONTEXT_CHANGED, so the planning loop would see the updated context. The transition service dispatches CONTEXT_CHANGED as its last step — if I called the service first, the context change would fire before the output was applied. The fix: apply output mapping first, then call the transition service. If the CAS fails (concurrent transition), the output mutation is harmless — the data is legitimate resolution data from the external actor, and the case is about to be evicted or the competing transition already won.

`SubCaseExecutionHandler` and `SubCaseCompletionService` needed tenancyId threaded through to methods that never had it. The original code called `markFaulted()` or `markCancelled()` directly — no events, no compound eval, no CONTEXT_CHANGED. All missing. The transition service needs tenancyId for persistence and event enrichment, so the method signatures grew by one parameter. The callers all had it available; nobody had passed it through.

## The quiescence tracker

A subtlety that only surfaced during migration. The planning module tracks CONTEXT_CHANGED publications for quiescence detection — the system is quiescent when every published change has been consumed. Two handlers called `quiescenceTracker.onContextChangePublished()` before dispatching CONTEXT_CHANGED. After migration, the transition service dispatches CONTEXT_CHANGED internally. If the tracker isn't notified, the counter drifts.

Worse: handlers that *didn't* dispatch CONTEXT_CHANGED before (the ones with missing effects) now do, via the transition service. Every new dispatch needs a matching tracker notification. The fix was adding `Optional<QuiescenceTracker>` to the transition service itself, called right before every CONTEXT_CHANGED dispatch. One place, always consistent.

## The adaptation terminal guard

One line, long overdue. `DefaultPlanAdaptationEvaluator` now checks whether the parent compound is already terminal before running adaptation. Without this, a concurrent transition that terminates the compound races with adaptation — the adaptation evaluator builds context from a compound that no longer exists, and the resulting `replaceCompound` call corrupts the plan model. The guard is `plan.getDefinitionStatus(compoundId).isTerminal()` — if true, return early.

## What this enables

Batch 1 is done. The spine is in place: every handler delegates to the transition service, the effect matrix is authoritative, and the protocol is testable in isolation. Batch 2 — compound completion semantics — builds directly on this. `evaluateCompletion` and `evaluateUnreachability` need to count only COMPLETED PlanItems, distinguish Primitive from Compound children, and detect MOfN/FirstWins unreachability. Those methods are called from inside the transition service's protocol. Having a single call site means the new completion logic is exercised consistently, no matter which handler triggered the transition.
