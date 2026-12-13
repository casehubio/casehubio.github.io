---
layout: post
title: "The Child That Finished First"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [sub-case, lifecycle, robustness, ordering]
---

# The Child That Finished First

A sub-case that faults should fault its parent's PlanItem. Obvious enough. But the fix uncovered a subtler problem: the SUBCASE_STARTED log was written *after* the child was started, and a fast child could finish before anyone recorded that it existed.

## The silent success

The robustness audit flagged `handleUngroupedCompletion` in `SubCaseCompletionService`. When a child case faulted or was cancelled, the parent PlanItem was marked COMPLETED anyway. The output mapping from the failed child — partial, possibly corrupt — was applied to the parent context. The parent continued as if everything worked.

The fix is a branch on `childStatus`. COMPLETED children get the existing path: apply output mapping, dispatch `SubCaseExecutionCompleted`, let `PlanItemCompletionHandler` mark it done. FAULTED or CANCELLED children skip the mapping, skip the event, and transition the PlanItem directly to FAULTED or CANCELLED via `transitionService`. The parent case still resumes from WAITING — it cannot hang — but the compound evaluation layer decides what happens next, not a hardcoded success assumption.

![Sub-case completion flow](images/2026-12-13-subcase-completion-flow.svg)

## The ordering problem

The second finding was more interesting. `SubCaseExecutionHandler` was calling `startCase` to spawn the child, then writing the SUBCASE_STARTED event log afterward. If the child finished before the log was written — possible with async event dispatch and a trivial child — the completion handler would look up SUBCASE_STARTED by childCaseId, find nothing, and return silently. The parent stays WAITING forever.

The fix: pre-generate `childCaseId = UUID.randomUUID()` before calling `startCase`. Write the SUBCASE_STARTED log first. Set the parent WAITING. Index the PlanItem for completion routing. *Then* start the child with the pre-allocated UUID. A new `startCase` overload on `CaseHubRuntime` accepts the caller's UUID instead of generating one internally.

But reordering exposed a hidden coupling. `delegatePlanItem` was doing two things: marking the PlanItem DELEGATED (correct — happens before the child starts) and marking fire-and-forget subcases COMPLETED (wrong — now happens before `startCase`). If `startCase` then failed, the PlanItem was already COMPLETED and couldn't be faulted.

The fix: split the fire-and-forget completion out of `delegatePlanItem`. It runs after `startCase` succeeds. If `startCase` fails, the PlanItem is still DELEGATED and can be transitioned to FAULTED. The parent gets resumed from WAITING by a new `resumeParentOnStartFailure` path.

![SUBCASE_STARTED ordering](images/2026-12-13-subcase-ordering.svg)

## Cache miss

The third fix was straightforward. Both completion paths called `caseInstanceCache.get(parentCaseId)` and bailed out silently on a miss. Now a `loadParent` helper falls back to `CaseInstanceRepository.findByUuid` and populates the cache on hit. The parent is always reachable if it exists.

Three fixes, all in two files. The pattern: reordering operations for correctness is not just about moving lines — it is about discovering which assumptions were invisible when the original order happened to be safe.
