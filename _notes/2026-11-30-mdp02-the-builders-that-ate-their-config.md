---
layout: post
title: "The Builders That Ate Their Config"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [pattern-builders, decomposition, api-design, audit]
series: issue-556-repository-audit-epic
---

# The Builders That Ate Their Config

*Continues from [The Loop That Forgot Its Answer](2026-11-30-mdp01-the-loop-that-forgot-its-answer.md).*

The repository audit surfaced a category of bug I hadn't expected to find in the orchestration layer: builder APIs that silently discard configuration depending on method call order, and decomposition strategies that drop plan steps without telling anyone.

Six findings. All of them share a root cause: mutable state set eagerly where it should be composed lazily.

## The Builder Problem

`LoopBuilder` has two termination knobs: `maxIterations()` and `exitCondition()`. Both directly replace `this.termination`. Call `exitCondition()` then `maxIterations()`, and the exit condition disappears. The loop runs for 100 iterations instead of stopping when the predicate is satisfied. No warning, no error — just wrong behaviour.

`DebateBuilder` has the same shape. `convergence()` sets a termination condition; `maxRounds()` replaces it. A debate configured with a convergence detector and a safety cap only gets the cap.

`ConditionalBuilder` is worse. Each `when()` call replaces the routing strategy and the candidate supplier. Only the last branch survives — the builder looks like it accumulates branches, but it doesn't.

The fix for all three is the same structural move: store configuration as fields, compose at `build()` time.

```java
// LoopBuilder — before
public LoopBuilder<T> maxIterations(int max) {
    this.termination = new MaxIterationsTermination<>(max);  // replaces everything
    return this;
}

// LoopBuilder — after
public LoopBuilder<T> maxIterations(int max) {
    this.maxIterations = max;  // stores the value
    return this;
}

@Override
public ExecutionModel<T> build() {
    // composes both fields at build time — order doesn't matter
    if (exitPredicate != null) { /* ... compose both ... */ }
    else { this.termination = new MaxIterationsTermination<>(maxIterations); }
    return super.build();
}
```

`ConditionalBuilder` needed a bigger change — `when()` now takes `Predicate<T>` instead of `Predicate<RoutingCandidate>`. The old signature evaluated the routing candidate; the new one evaluates the execution state, which is what the predicate actually needs to decide on. An `otherwise()` method provides the default branch.

![Builder composition — before and after](images/builder-composition.svg)

## The Planner Problem

The decomposition strategies had a different flavour of silent data loss.

`LlmDecomposition` asks an LLM to produce a plan, then resolves each step against the available agents. When the LLM names an agent that doesn't exist, `resolveAgent` returns null, the step is silently skipped, and the plan comes back shorter than intended. Same for subtasks that exceed the max recursion depth — logged and dropped. The fix: throw with the agent name and available agents in the message. If the LLM hallucinated an agent, the caller needs to know.

`HtnExecutor` flattens an HTN plan into a sequence of agent invocations. It never checks `PrimitiveTask.precondition()` before dispatch or `OutputContract.validate()` after the result. A task with a type contract (`OutputContract.type(Integer.class)`) runs, produces a string, and the executor treats it as success. We wrapped the invoker to intercept both — precondition failure returns `FAILURE` before the agent runs, contract violation returns `FAILURE` after.

`CapabilityDependencyDecomposition` — the GOAP planner — had a subtler issue. An action whose preconditions include a type it also produces can satisfy its own precondition. The planner would select it even when the precondition type wasn't available from anywhere else. The fix is a one-line exclusion in `findProducer`: skip actions that require the type being searched for.

## What These Share

Every finding is the same antipattern: an API that silently produces a wrong result instead of failing. The builder silently drops your convergence condition. The planner silently shortens your plan. The executor silently ignores your contract.

Fail-fast is a cliché, but these bugs are why it's a cliché. A thrown exception at configuration time is infinitely more useful than a plan that runs to completion and produces the wrong answer.
