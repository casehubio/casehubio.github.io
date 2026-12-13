---
layout: post
title: "The Compound That Couldn't Fail"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, compounds, robustness, concurrency]
series: issue-1390-planning-robustness
---

# The Compound That Couldn't Fail

A compound with MOfN(2) semantics and three bindings. Two fault. One completes. The compound declares success — because `evaluateCompletion` counted any terminal status toward the threshold. FAULTED counted the same as COMPLETED. The compound literally could not fail.

This is the second defect class the planning robustness audit surfaced, after the transition protocol gap [covered earlier](2026-12-13-mdp01-thirteen-symptoms-one-cause.md). The transition service gave us one place for post-transition effects. Now the question was: what do those effects actually evaluate?

## Completion was counting wrong

Three things were broken in `evaluateCompletion`:

It counted Primitive children in the structural total. Primitives are template definitions — they don't execute. Only Compound children and scoped binding PlanItems participate in completion. A Primitive stuck at PENDING would block completion forever, even when every actual worker had finished.

It counted `isTerminal()` toward thresholds. For All semantics, this produced the right result accidentally — all items need to reach a terminal state either way. For MOfN and FirstWins, it was wrong. A FAULTED item satisfied the threshold, so a compound with FirstWins would "complete" on the first failure.

There was no unreachability detection. If two of three MOfN participants faulted, the remaining live count plus completed count was below the threshold — completion was mathematically impossible. Nothing detected this. The compound would sit at RUNNING indefinitely, waiting for items that could never arrive.

![Compound completion: before and after](images/compound-completion-before-after.svg)

The fix separates the two questions. `evaluateCompletion` now counts only COMPLETED status and excludes Primitives. `evaluateUnreachability` checks whether the threshold can still be reached: for All, any non-COMPLETED terminal item makes it unreachable; for MOfN, `completedCount + liveCount < m`; for FirstWins, all terminal with none completed. The evaluator calls both — completion triggers COMPLETED, unreachability triggers FAULTED.

## Cascading was everyone's problem

The old `faultCompound` method cancelled only PENDING scoped items and transitioned the compound to FAULTED. RUNNING items survived. Nested compounds were untouched. Each caller — the adaptation evaluator's concession path, the lifecycle evaluator's exit-condition path — had to assemble its own cascade logic from whatever pieces it had access to.

`terminateCompound` replaces all of them. One call, one target status, one cascade. It transitions the compound, cancels every non-terminal child item through `PlanItemTransitionService` (so cancellations persist and fire state events), recurses into nested compounds, emits the `CompoundCompletedEvent`, and evaluates the parent compound's completion. The callers shrank to single-line delegations.

The review caught that the first implementation called `item.markCancelled()` directly — skipping persistence and state events entirely. The same pattern the transition service was designed to prevent. Fixed by injecting `PlanItemTransitionService` via setter (breaking the circular dependency with the evaluator) and routing cancellations through `transition()` with `withinCascade` context.

## Replanning under load

`replaceCompound` had three problems that only mattered under concurrent access.

The compound's RUNNING status was destroyed and recreated as PENDING — because the method removed the old definition state, re-registered the new compound (which creates PENDING state), and never restored the original. After replacement, the compound silently reverted to PENDING, and no bindings could be dispatched because the lifecycle evaluator skips compounds that aren't RUNNING.

Displaced PlanItems in RUNNING or DELEGATED status were left behind. Only PENDING items were cleaned up. After replacement, the old items were orphaned — still tracked, still accumulating state events, but belonging to bindings that no longer existed in the compound.

Nested compound definitions weren't recursively removed. Their definitions and scoped binding entries leaked into the parent index, poisoning future lookups if binding names were reused.

The fix adds a `ReentrantReadWriteLock` to `DefaultCasePlanModel`. Read lock guards `evaluateCompletion`, `evaluateUnreachability`, `getAllCompounds`, `getCompoundsByStatus`. Write lock guards `replaceCompound` and `promoteToCompound`. Inside the write lock, `replaceCompound` saves the execution state before removal, recursively cleans nested compound definitions (including their scoped binding parent-index entries), obsoletes all non-terminal displaced items, re-registers the new compound, and restores the saved state.
