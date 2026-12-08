---
layout: post
title: "The State That Wasn't Yours"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [multi-swarm, topology, concurrency, per-case-isolation, code-review]
series: issue-571-swarm-multi-swarm-correct
---

# The State That Wasn't Yours

`MultiSwarmTopology` had a contract that looked right: `configure()` returns a `TopologyRuntime`, one per case. The runtime holds the plan, receives events, processes signals. Clean separation. Except the runtime was a shell — two fields and a delegate back to `this`. Every `ConcurrentHashMap` that tracked beliefs, progress, completed members, pending notifications, and resource claims lived on the topology instance. Two cases on one topology? Same maps. Same beliefs. Same completion tracking.

The fix was structural: move all per-case state into `MultiSwarmRuntime`. The topology becomes a stateless factory holding shared configuration — the registry, the bus, the scorer and gate factories. The runtime owns its own `beliefSet`, its own `latestProgress`, its own `completedMembers`. When a signal arrives on the shared bus, each runtime filters by `caseId` before processing.

![MultiSwarmTopology before and after per-case state extraction](images/2026-12-08-multiswarm-before-after.svg)

That filter is where it got interesting.

## The Leak You Don't See Until You Iterate

The `processSignal` entry point correctly filters: if the signal's source swarm doesn't belong to this case, skip it. So case A's runtime only processes case A's signals. Good. But inside `processL1Finding`, the method iterates *all* relevance scorers to decide whether a finding is worth promoting to a belief. Those scorers are shared across cases — the topology creates one per registered swarm, regardless of case. A finding from case A's swarm gets evaluated against case B's scorer. The scorer is a stateless function, so the evaluation doesn't contaminate case B's state. But `processHandoff` has the same iteration pattern, and there the result matters: it picks the best handoff target from all scorers, potentially routing a handoff to a swarm that belongs to a different case entirely.

We didn't catch this during implementation. The per-case isolation test verified `MemberCompleted` and `isAllComplete()` — which do have correct caseId filtering. It didn't exercise finding or handoff processing.

A fresh code reviewer caught it. It read the spec, which explicitly said to move `relevanceScorers` and `escalationGates` into the runtime, and flagged that the implementation kept them shared. The fix was simpler than moving them: add `!descriptor.caseId().equals(caseId)` to the iterator guard in `processL1Finding`, `processHandoff`, and `processL1Progress`. Same effect, less disruption, and the scorers stay where the registry listener can manage them without per-case routing.

The same review caught a second leak: `BudgetGatedConflictMediator` stores a volatile `AgentBudgetView` field. Each runtime's `configure()` calls `bindPool()` on the shared mediator. The second case overwrites the first case's budget view. All mediation for case A charges against case B's pool. The fix: each runtime creates its own `BudgetGatedConflictMediator` wrapping the topology's underlying primary and fallback mediators.

## The Floor That Was a Ceiling

`GraduationState` had a scope floor — `forceScope("agent-1", TASK_ADAPTATION)` sets a minimum autonomy level. Except the floor check was in `upgrade()`, not `downgrade()`. It prevented agents from being promoted above the floor, which is the opposite of a floor. The downgrade path had no check at all — an agent could be demoted below the forced scope.

The fix moved the floor check to `downgrade()` and removed it from `upgrade()`. A floor prevents falling below a threshold. It doesn't cap growth. The existing test `upgrade_clampedByScopeFloor` had been asserting the wrong behaviour — it expected upgrade to be clamped, which is what the broken code did.

## Twelve Findings, One Pattern

The session addressed twelve audit findings across nine child issues. The common thread: shared mutable state in classes that look single-instance but get used per-case. `SwarmContext` used volatile fields for compound updates that aren't atomic. `CoordinationBus` used lambda identity for unsubscribe, which never works. `ProvisioningReasoner` built empty contexts because the swarm state fields were null.

Each fix was local. The architectural decision — per-case state extraction first, then bug fixes — meant every subsequent fix landed on the corrected foundation. The alternative — fix bugs in the shared-state architecture, then extract — would have required reworking the fixes.

The code review wasn't optional and wasn't ceremonial. It found two correctness bugs that passed all 2587 tests. The tests verified the right things but didn't verify enough of them. Fresh eyes on a spec-to-implementation diff found what session context normalised.
