---
layout: post
title: "Two Persistence Traps in Compound Lifecycle"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [persistence, compounds, cold-start, adaptation, planning]
---

# Two Persistence Traps in Compound Lifecycle

Both of these came out of the #1454 spec review. Neither was introduced by that work — they were pre-existing, waiting for anyone who adapted a compound with non-ALL completion semantics, or who had running items displaced by a compound replacement and then restarted the engine.

## The Format Nobody Checked

`CompletionSemantics` is a sealed interface with three records: `All`, `MOfN`, and `FirstWins`. When a compound gets persisted, `persistCompound()` serializes the completion semantics to the store. When the engine cold-starts, `parseCompletionSemantics()` reads that string back and reconstructs the object.

The problem: they were speaking different languages.

`persistCompound()` called `.toString()` on the record — producing Java's default record format: `All[]`, `MOfN[m=3]`, `FirstWins[]`. But `parseCompletionSemantics()` expected the DB enum format: `"ALL"`, `"M_OF_N:3"`, `"FIRST_WINS"`. On cold start, the parser wouldn't recognise `MOfN[m=3]`, so it silently fell through to the `all()` default. An adapted compound with M-of-N completion semantics would wake up thinking it needed all children to complete.

![CompletionSemantics round-trip mismatch](images/2026-12-30-completion-semantics-roundtrip.svg)

Three formats exist in the system: DSL (`"all"`, `"firstWins"`, `"3"`), DB (`"ALL"`, `"FIRST_WINS"`, `"M_OF_N:3"`), and Java's `.toString()` (`All[]`, `MOfN[m=3]`, `FirstWins[]`). The DSL parser and the DB parser are separate methods, each correct for its own format. The bug was `persistCompound()` using `toString()` where it needed the DB format.

The fix is a `toDbString()` default method on the sealed interface:

```java
default String toDbString() {
    return switch (this) {
      case All a -> "ALL";
      case FirstWins fw -> "FIRST_WINS";
      case MOfN mOfN -> "M_OF_N:" + mOfN.m();
    };
}
```

The sealed `permits` clause means adding a new subtype without updating this switch is a compile error, which is the right safety net. `persistCompound()` now calls `.toDbString()` instead of `.toString()`.

## The Transition That Skipped Persistence

`replaceCompound()` is the method that handles compound adaptation — when the planner rewrites a compound's children in response to new evidence. Part of that process is obsoleting the displaced items: plan items that belonged to the old compound's bindings but aren't part of the new one.

The method was calling `item.markObsolete()` directly on each displaced item. That updates the in-memory state correctly. But it bypasses two things that `PlanItemTransitionService.transition()` normally does: writing the new status to `PlanModelStore`, and firing a `PlanItemStateChangedEvent`.

The persistence gap is the dangerous one. After a restart, the store still has those displaced items as RUNNING or DELEGATED. The recovery path resurrects them — zombie plan items that should have been dead.

![replaceCompound displaced item persistence](images/2026-12-30-displaced-item-persistence.svg)

The fix follows a principle we've been applying throughout the planning module: `CasePlanModel` is a data model, not a service. It shouldn't have a dependency on `PlanModelStore`. So instead of wiring the store into the model, we changed `replaceCompound()` to return `List<PlanItem>` — the displaced non-terminal items — and let the caller (`DefaultPlanAdaptationEvaluator.applyRevision`) mark them obsolete and persist the status change. The caller already has `planModelStore` and already does exactly this pattern for pending steps earlier in the same method.

This also uncovered a sibling bug: `promoteToCompound()` does the same thing — calls `markObsolete()` without persisting. Same pattern, different code path, filed as a follow-up.

## What These Share

Both bugs are invisible at runtime. The in-memory state is correct — everything works until the engine restarts. Cold start is where the truth comes out: the store has what was persisted, not what was computed. When the two diverge, the engine silently reverts to stale state.

The pattern is worth watching for: any time an in-memory state change happens without a corresponding store write, there's a cold-start trap waiting.
