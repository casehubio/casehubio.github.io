---
layout: post
title: "The Adapter That Couldn't Stop"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [engine-adapter, bug-fix, timeout, checkpoint, judgment]
---

# The Adapter That Couldn't Stop

The engine adapter is the bridge between agency's orchestration framework and the engine's worker pipeline. YAML declares a pattern — sequence, debate, supervisor — and the adapter compiles it into an `ExecutionModel`, runs it inside the engine's scheduling infrastructure, and reports results. That's the theory. In practice, the adapter had seven bugs that made it unreliable under anything but the happy path.

A repository audit surfaced them. Each one was confirmed by tracing the code, not by guessing from symptoms. The fixes tell a story about what goes wrong when an adapter layer handles half the lifecycle and silently drops the rest.

## The Timeout That Wasn't

The handler wraps pattern execution in a virtual thread, calls `future.get(timeout, MILLISECONDS)`, and catches `TimeoutException`. Looks correct. The problem: the executor was managed by `try-with-resources`, and `ExecutorService.close()` calls `shutdown()` then waits for all tasks to finish. When the agent hangs, the handler catches the timeout, calls `driver.cancel()`, tries to return — and blocks on `close()` for as long as the hung agent lives.

The fix replaces try-with-resources with explicit lifecycle management. On timeout, `shutdownNow()` interrupts the virtual thread immediately. The handler returns within its time budget regardless of what the agent is doing.

## The Checkpoint That Forgot

Checkpoint resume was designed to let a pattern execution pick up where it left off after a crash. The `ResumableDriver` correctly skips past completed iterations. But the `CheckpointingListener` that writes checkpoints was always constructed fresh — `completedIterations = 0`, `allResults` empty. The first checkpoint after resume overwrites the prior results with iteration 1 and a single result.

The listener now accepts initial state from the checkpoint being resumed from. Iteration counts and results carry forward. A secondary issue — stale checkpoints from completed runs causing incorrect resumes on re-invocation — needs `EventLogRepository` delete support, which is tracked separately.

![Handler execution pipeline — before and after](images/handler-execution-before-after.svg)

## The Judgment That Always Escalated

The `LlmJudgmentPhase` constructs a `VerificationContext` with the execution context cast to `JudgmentTarget`. In the typical pattern execution case, the execution context isn't a `JudgmentTarget` — it's whatever the pattern was running against. The target comes out null. `SchemaValidationVerifier` calls `context.target().resolutionType()` → NPE → caught by the outer try → always `Escalated`. The LLM verifier has the same NPE, but its own catch returns `Accepted` — so schema verification silently fails while LLM verification silently passes, regardless of the actual output.

Both verifiers now guard against null target. Schema verification returns `Accepted` when there's no schema to validate against. LLM evaluation builds its prompt from whatever context is available.

A related fix: the REJECT prefix stripping used `substring(7)` assuming "REJECT " (six letters plus space). When the LLM says "REJECTED because..." — which it does — the substring eats one character too many, turning the feedback into "D because...". The fix walks past the keyword character by character instead of assuming a fixed length.

## The Scheduler That Swallowed

`LlmJudgmentScheduler` dispatches judgment to a virtual thread. When `AgentText.invoke()` throws — API down, model unavailable, malformed response — the exception was caught, logged, and discarded. No `JudgmentCompletedEvent` was published. The engine was waiting for a judgment response that would never arrive. The case blocks forever with no timeout, no retry, no recovery.

The catch block now publishes a REJECT response with the error details. The engine receives it and can proceed with its own error handling — fail the binding, retry, or escalate.

## The Model That Was Null

`PatternWorkerFunctionProvider` parsed the pattern type, checkpointing flag, and constraints from the YAML — but passed `null` as the `ExecutionModel`. Every code path that touched `model.routing()` or `model.listeners()` threw NPE. The handler caught it inside its broad try and returned a generic failure, hiding the root cause.

The provider now parses the agent list from the pattern YAML and builds a proper `ExecutionModel` using the routing strategy matched to the pattern type. Sequence gets `SequentialRouting`, parallel gets `SelectAllRouting`, debate gets `RoundRobinRouting`. The agents are placeholder `ExternalAgent` refs — the `EngineAgentInvoker` overrides the actual dispatch at runtime.

## What This Changes

The engine adapter was functionally a stub for anything beyond the simplest happy path. A hung agent blocked the engine thread. A resumed execution corrupted its own checkpoints. A judgment failure silently deadlocked the case. These are the kinds of bugs that don't surface in unit tests with mocked dependencies — they appear when the adapter meets the engine's scheduling infrastructure under real conditions.

The adapter now handles the lifecycle it's responsible for: execution bounded by time, checkpoints that survive resume, judgments that report failure, and a model that actually exists when the handler tries to use it.x
