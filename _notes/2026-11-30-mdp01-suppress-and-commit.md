---
layout: post
title: "Intercepting Listener Callbacks: The Suppress-and-Commit Pattern"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [playbook-runner, trace, design-pattern, recovery]
---

# Intercepting Listener Callbacks: The Suppress-and-Commit Pattern

The playbook runner's step loop delegates trace collection to a `StepExecutionListener` — `beforeStep` pushes a frame, `afterStep` pops it and emits a trace node. Clean separation. The listener doesn't know about recovery, and the step loop doesn't know about trace internals.

That separation broke down when we added recoverable failures. When a step fails and a recovery sub-playbook fixes the environment, the step gets re-evaluated. The listener sees two complete lifecycles: a `beforeStep`/`afterStep` pair for the failure, then another pair for the successful retry. The trace shows two sibling nodes — `FAILED` then `EXECUTED` — for what was conceptually one step that recovered.

![Before and after trace shape](images/recovered-trace-before-after.svg)

The infrastructure was already in place. `StepOutcome.RECOVERED` existed. `StepTraceCollector` had a recovery-aware `exitStep` overload that accepts a sub-playbook trace as a child node. `RecoveryOutcome` carried the sub-playbook's trace tree. None of it was wired in — the step loop had no way to intercept the listener callbacks that `StructuralStepEvaluator` fires unconditionally.

The obvious approaches were messy. Post-hoc node replacement — let the `FAILED` node emit, then swap it out — is fragile under concurrency and assumes the failed node is always the last child. A wrapper class around the trace collector adds indirection without real encapsulation benefit since the step loop already owns both objects.

What we went with instead: a one-shot suppress flag on `StepTraceCollector`. Calling `suppressNextAfterStep()` before evaluation means the next `afterStep` becomes a no-op — the frame stays open on the stack. The step loop then commits the trace node directly, choosing the outcome (`RECOVERED` or `FAILED`) and attaching the sub-playbook trace as a child. For the re-evaluation, `StructuralStepEvaluator.evaluateQuietly()` dispatches the step without listener callbacks, so the retry produces no trace entry at all.

```java
if (mayRecover) {
    traceCollector.suppressNextAfterStep();
}
Result result = evaluator.evaluate(step, resolver, stepRunner);

if (recovery.recovered()) {
    StepTraceNode subTrace = recovery.subResult() != null
                             ? recovery.subResult().trace() : null;
    result = evaluator.evaluateQuietly(step, resolver, stepRunner);
    StepOutcome outcome = result.isSuccess()
                          ? StepOutcome.RECOVERED : StepOutcome.FAILED;
    traceCollector.exitStep(action, outcome, Map.of(), subTrace);
}
```

The pattern itself is worth naming because it solves a general problem: when a callback-driven lifecycle needs retroactive control by a caller who discovers information *after* the callback fires. The listener contract stays clean — `beforeStep`/`afterStep` don't need recovery parameters. The caller gets precise control over what the trace records. And the existing `exitStep` overload does the actual work, so no new node construction was needed.

The one risk is a missed commit — if `suppressNextAfterStep()` is called but no `exitStep` follows, the frame stack corrupts. Every branch of the conditional in the step loop commits, and the flag is one-shot (resets on the next `afterStep` call), so the blast radius of a mistake is exactly one step's trace. Acceptable for the precision it buys.

The trace now shows what actually happened: a step that failed, was recovered by a sub-playbook, and succeeded on retry — as a single `RECOVERED` node with the recovery's trace as a child. The internal mechanics of suppress-and-retry are invisible. That's the whole point of a trace: show the observer what matters, not every implementation detail of how it got there.
