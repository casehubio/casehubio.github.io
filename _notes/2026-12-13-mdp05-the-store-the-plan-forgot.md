---
layout: post
title: "The Store the Plan Forgot"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, compensation, robustness, persistence]
series: issue-1390-planning-robustness
---

# The Store the Plan Forgot

Continuation of the [planning robustness series](2026-12-13-mdp01-thirteen-symptoms-one-cause.md).

Compensation is the undo path. A case completes, something goes wrong downstream, and the system walks the saga backward — firing compensating bindings in reverse dependency order. The logic was all there: reverse topological sort, step-by-step advancement, event-driven observer. It just never found anything to compensate.

The bug was a lifecycle mismatch between case completion and compensation triggering, and it hid behind a reasonable-looking method call.

## Three defects, one root cause

`fireNextCompensationStep` opened with:

```java
CasePlanModel plan = blackboardRegistry.getOrCreate(caseId, tenancyId);
List<PlanItem> completedItems = plan.getAllPlanItems().stream()
    .filter(pi -> pi.getStatus() == TaskStatus.COMPLETED)
    // ...
```

The `CasePlanModel` is an in-memory structure — a transient cache of the plan's current state. When a case completes, the plan model gets evicted from the `BlackboardRegistry`. Compensation runs *after* completion. `getOrCreate` creates a fresh empty plan. `getAllPlanItems()` returns nothing. The saga declares success: nothing to undo.

The durable record of what happened lives in `PlanItemStore` — every status transition persists there via `PlanItemTransitionService`. The compensation code was asking the cache instead of the store.

Two more defects cascaded from this:

Compensation items were created as PlanItems and added to the plan model, but never saved to `PlanItemStore`. If the plan got evicted mid-compensation, the compensating items vanished. No persistence meant no recovery.

After dispatch, compensating items were marked DISPATCHING but never transitioned to RUNNING. The CAS rules don't allow DISPATCHING → COMPLETED directly — the item sat there, inert. For `CapabilityTarget` workers, the item needs to reach RUNNING before the worker execution handler can resolve it.

![Compensation lifecycle: before and after](images/compensation-lifecycle-fix.svg)

## The fix

The source of truth moved from the plan model to the store. `fireNextCompensationStep` now queries `planItemStore.findByCaseId()` for `PlanItemRecord`s with COMPLETED status, cross-referenced against the binding definitions for `compensatedBy`. The topological sort works on records directly — no need to hydrate PlanItem objects from COMPLETED records (which `PlanItem.restore()` rightly refuses; it only accepts RUNNING or DELEGATED).

Already-compensated tracking uses a two-source check: store records with the compensating binding name in COMPLETED status, plus the in-session plan model for items created during the current compensation run. This handles both fresh compensation and re-triggered compensation after a COMPENSATION_FAULTED state.

After dispatch, the status transition matches the target type. CapabilityTarget items go PENDING → RUNNING directly — they skip DISPATCHING because the dispatch is synchronous within the compensation service. JudgmentTarget items go PENDING → DISPATCHING → DELEGATED, matching the normal judgment scheduling flow. Both paths persist the compensation item to `PlanItemStore` immediately after dispatch, with full record metadata.

The result: compensation now works after plan eviction, items reach the status their handlers expect, and the saga state survives across any number of eviction cycles.

## What it closes

This was the fourth and final batch of the planning robustness work. The first three batches — [the transition protocol](2026-12-13-mdp01-thirteen-symptoms-one-cause.md), [handler migration](2026-12-13-mdp03-eleven-handlers-one-protocol.md), and [compound completion](2026-12-13-mdp04-the-compound-that-couldnt-fail.md) — fixed how plan items move through their lifecycle. This one fixed compensation to source its data from durable storage instead of the transient cache.

The pattern across all four batches is the same: in-memory convenience hiding a persistence gap. The transition service was scattered across handlers. Completion counted wrong statuses. Replanning clobbered live data. And compensation queried an empty cache. Each one was a gap between what the code assumed about memory and what actually survived across lifecycle boundaries.
