---
layout: post
title: "The Loop That Forgot Its Answer"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [execution-model, failure-policy, degradation, audit]
series: issue-556-repository-audit-epic
---

# The Loop That Forgot Its Answer

The execution driver had an aggregation strategy. It ran it. It stored the result. Then it threw the result away and asked the termination condition to decide — without telling it what the aggregation found.

A voting pattern with three agents would collect votes, run `MajorityVote`, compute a winner — and return the raw `List<AgentResult>` to the caller. The winner was computed and discarded in the same method. The supervisor pattern was worse: when the LLM said "done, the task is complete," the routing layer mapped that to `Unresolvable` and the driver returned `Failed`.

The root cause was structural. `TerminationContext` had four fields — state, iteration count, elapsed time, and results — but no aggregation result. The driver stored aggregation in `RunContext` but never plumbed it through. Every consumer of `TerminationContext` was making decisions without the information that mattered most.

![Aggregation flow before and after the fix](images/aggregation-flow-before-after.svg)

The fix added `Optional<AggregationResult>` to `TerminationContext` and `Optional<Object> previousState` to `AggregationContext`. The first lets termination strategies see what aggregation decided. The second lets multi-round patterns like the English auction carry state between iterations — without it, every round was round one.

## FailurePolicy Was Configuration That Nobody Read

`FailurePolicy` had fields for agent retry counts, backoff strategies, exhaustion actions, and deadlock handling. None of them were read. The `agentRetry` field specified three retries with one-second fixed backoff and FAIL on exhaustion — the defaults that `FailurePolicy.defaults()` created for every execution model — but `invokeAgent()` never retried anything. It caught the exception, logged it, returned a FAILURE result, and the driver carried on as if nothing happened.

The sequence pattern was the most visible symptom. A three-step sequence where the second agent failed would continue to the third agent, return the third agent's output as `Completed`, and nobody would know the second step had failed.

We wired all of it. Agent retry with configurable backoff (fixed, exponential, exponential with jitter) lives in `invokeAgent()` now. When retries exhaust, the `onExhausted` policy takes over — FAIL, ESCALATE, or SKIP. Aggregation deadlock routes through `onDeadlock`. The sequence stops on the first failure. `RETRY_BROADER` for routing is stubbed with a warning because candidate expansion doesn't exist yet — but it handles the enum value instead of ignoring it.

## The Concurrency Bugs Were Textbook

Three race conditions in the degradation subsystem, all the same pattern: CAS-then-write where the write should come first.

`LatencyDegradationTrigger` would CAS from CLOSED to OPEN, then set `openedAt = Instant.now()`. A concurrent thread calling `checkRecoveryTimeout()` would see OPEN state but read a stale `openedAt` from the previous OPEN period — and immediately transition to HALF_OPEN. The fix is one line: set `openedAt` before the CAS. If the CAS fails, the stale timestamp is harmless because nobody reads it when the state isn't OPEN.

`DegradationAwareSummariser` had the same pattern with `previouslyDegraded` and `degradedSinceMs`. `CascadeHandler` had an irreversible latch — once cascade triggered, it never recovered, even after all loops came back up. Added a recovery check and `CascadeDegradationTrigger.deactivate()`.

The budget path had a subtler bug. `BudgetAwareSummariser` returned `previous` on denied — which on first call was null. That null flowed through `ContentSummariser.asSummariser()` into `List.of(null)`, which throws `NullPointerException`. On later calls it replayed the stale previous result as new output. The fix: return null (meaning "no output this batch"), and null-guard the `asSummariser()` bridge.

## What It Adds Up To

Eleven findings from the audit, all confirmed by tracing the code. The execution loop now returns real results, enforces failure policy, and doesn't let listener exceptions abort the run. The degradation path doesn't race on its own state. The changes touch the core execution driver, the aggregation and termination records, the routing sealed hierarchy (`Done` is new), `MajorityVote` (requires actual majority now, not plurality), `JudgeConvergence` (exception-safe, round-gated), and `TerminationCondition.or()` (short-circuits instead of evaluating both sides).

The pattern builders — where call order silently drops conditions — are next.
