---
layout: post
title: "State Machines That Never Finish"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [state-machines, negotiation, judgment, deliberation, audit]
---

# State Machines That Never Finish

Three deliberation state machines — negotiation, judgment, and intention — defined terminal states but couldn't reach them. The fold methods that set DEADLOCKED, APPROVED, and REJECTED existed. Tests called them. Production code didn't.

This is a specific failure mode: the state machine is correct on paper, the fold transitions are correct in isolation, and the tests pass by calling the transitions directly. What's missing is the *driver* — the projection or protocol that processes messages and decides when a transition should fire. The gap between "this transition exists" and "something triggers it" is invisible to unit tests that mock the trigger.

## What Was Broken

The audit found 11 issues across the three state machines and their supporting infrastructure. The pattern was consistent: terminal states existed as dead code, caches grew unbounded because nothing evicted them, and timing checks measured the wrong thing.

![Before and after: negotiation and judgment terminal state reachability](images/negotiation-deadlock-before-after.svg)

**Negotiation** could agree and withdraw, but never deadlock. `NegotiationFold.deadlock()` sat unused — when all parties rejected a proposal, the state stayed PENDING forever. The tricky part: for unanimous acceptance, deadlock detection from messages alone is impossible. A rejection on one proposal doesn't mean the negotiation is over — the rejecting party can counter-propose, which resets all responses. For majority and threshold policies, the math is different: once enough parties have rejected, no counter-proposal changes the arithmetic. We added `AcceptancePolicy.isImpossible()` with that distinction baked in.

A related bug: a proposer sending a DECLINE with the wrong correlationId would withdraw the entire negotiation. The correlationId check only ran for non-proposer declines.

**Judgment** was worse. `JudgmentProjection` faithfully recorded each verdict via `submitVerdict()` but never evaluated whether agreement had been reached. The `approve()`, `reject()`, and `escalate()` fold methods were called exclusively from tests. The protocol cache held every judgment channel entry forever because terminal state — the eviction trigger — could never occur.

The fix introduces `JudgmentAgreementPolicy`, a projection-level interface that evaluates `JudgmentState` after each verdict. When all reviewers have submitted, it calls `approve()` or `reject()` depending on the policy (unanimous, majority, threshold). ESCALATED remains an orchestrator-only outcome — `JudgmentVerdict.Decision` has APPROVE and REJECT, not ESCALATE. That's architecturally correct: the projection handles quorum, the orchestrator handles escalation chains.

A subtler bug: `JudgmentProjection` used `Instant.now()` for verdict timestamps instead of `message.createdAt()`. Incremental projection from a cache hit produced different timestamps than a full replay — same messages, different state.

**Intention** had no lifecycle guards at all. `JointIntention` was a record with transition methods that worked from any state. DROPPED could re-activate. FULFILLED could be dropped. The fix enforces the state machine: `activate()` from FORMED or RECONSIDERING only, `fulfill()` from ACTIVE only, `drop()` from any non-terminal state.

## The Caching Duplication

All three `ChannelProtocol` implementations — conversation, negotiation, judgment — copied the same caching scaffold. Each had a `ConcurrentHashMap<UUID, CachedProjection>`, a `matches()` method, and inline eviction logic. Three copies, three different eviction behaviours, three different bugs.

We extracted `CachingChannelProjector<S>` — a generic utility that handles the cache-hit/miss logic, participant matching, and explicit eviction. Each protocol now constructs one and delegates to it. The eviction policy is the caller's responsibility: negotiation and judgment evict on terminal state, conversation never evicts (conversations are open-ended).

## The Timing Bugs

`DeadlineTermination` compared the last proposal's creation timestamp against the deadline — a stalled negotiation with no new proposals would never time out. The fix is obvious in hindsight: compare the clock against the deadline, not the message timestamp. We added a `Clock` parameter for testability.

`MaxRoundsTermination` fired when `round() >= maxRounds`, but `round()` returns the number of proposals. A proposal is added before anyone can respond to it, so the termination condition fired before the last proposal could receive any answers. The fix: a "round" is complete only when all non-proposer parties have responded.

## JudgmentPolicy Dispatch

`JudgmentPolicy` had three interacting bugs. When a verifier returned an ESCALATE signal, the code broke out of the retry loop and fell through to `applyExhaustion()`, which produced a Rejected decision — the ESCALATE signal was silently converted to a rejection. The fan-out dispatch, despite its name, ran callers sequentially in a for-loop. And `dispatchTimeout`, configured on the builder, was stored but never read — `DirectJudgmentDispatcher` called `.await().indefinitely()`.

The fixes: ESCALATE from a verifier now returns `Escalated` immediately. Fan-out dispatches callers in parallel via `CompletableFuture`. Timed-out callers are missing votes, not vetoes — agreement evaluates over the responses that arrived.

## What This Opens Up

The immediate effect: negotiation channels that hit an impasse now signal DEADLOCKED instead of hanging. Judgment channels that complete their review cycle release their cache entries. Intention lifecycles catch programming errors at the transition point instead of silently producing invalid state.

The larger effect is in the caching consolidation. Three different protocol cache implementations meant three different places to get eviction wrong. One shared base means the fix happens once. When we add the fourth protocol (or the fifth), it inherits correct caching by default.
