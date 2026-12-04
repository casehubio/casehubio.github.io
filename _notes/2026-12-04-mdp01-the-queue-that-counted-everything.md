---
layout: post
title: "The Queue That Counted Everything"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [multi-swarm, escalation, belief-revision, conflict-mediation, bug-fix]
---

# The Queue That Counted Everything

The multi-swarm topology has four bugs that share a theme: global state used where local state belongs. An escalation gate that counts every notification in the system, not just the ones relevant to the swarm being evaluated. A conflict router that picks whichever swarm the iterator reached, not the swarm that owns the contracted belief. A mediator labelled "first claimer wins" that awards the latest claimer. An LLM mediator that throws on bad input instead of falling back gracefully.

The escalation bug was the subtlest. `processL1Progress` computed `conflictLevel` as `pendingNotifications.size() / numSwarms` — a global ratio. Each progress event from any swarm pair inflated the number for every other pair. Swarm B, with zero conflicts, would see escalation candidates purely because swarms A and C were fighting. The fix counts only notifications between the specific swarm pair being evaluated. Per-pair, not per-system.

The conflict routing bug was structural. When a new finding contradicts an existing belief, AGM revision contracts the old belief. The notification about that contradiction should go to the swarm that contributed the contracted belief — it's their conclusion being overturned. Instead, `processL2Finding` received a `targetSwarmId` from the relevance scorer's iteration and sent the notification there. The scorer iterates over all interested swarms; whichever it reached when the contradiction triggered got the notification. We removed the parameter entirely — the contracted belief already carries its owner's `swarmId()`.

The heuristic mediator was a one-line swap with a two-line description fix. In `processResourceClaim`, the source is the new claimer, the target is the existing one. `resolveResourceHeuristic` sent the loser notification from source to target — telling the first claimer they lost. Backwards. The notification now goes from target to source: the first claimer tells the new claimer to yield.

The LLM mediator had two distinct problems. First, `parseResolution` passed the raw confidence from the LLM response straight into `SwarmConclusion`, which validates [0,1]. An LLM returning 1.5 or -0.3 would throw `IllegalArgumentException`. A `Math.max(0.0, Math.min(1.0, ...))` clamp before construction fixes that. Second, `toMediationResult` threw `MediationException` on parse errors and agent failures — which the `BudgetGatedConflictMediator` then caught and silently swallowed. We changed both: errors return `FallbackApplied` with a descriptive action tag, and the budget wrapper logs the exception before falling back.
