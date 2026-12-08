---
layout: post
title: "The Goal Chain Goes Live"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [goal-graph, pre-flight, executor, variable-flow, intervention]
---

# The Goal Chain Goes Live

The goal graph has been able to plan a setup sequence for a while now — `GoalBackedPreFlight` resolves a target goal, backward-chains through its dependencies, and produces a flat `PreFlightSequence` of steps. What it couldn't do was run them. The sequence was a plan with no executor.

That gap is closed. `PreFlightExecutor` walks the sequence step by step, resolving each step type through the `PluginRegistry`, executing it, and feeding its outputs into the next step as interpolated variables. The interesting parts are what happens between steps.

## Variable flow

The Signal registration sequence is the motivating example. Three steps, each feeding the next:

1. `select-number` picks a phone number from a telephony provider → outputs `{number: "+447..."}` 
2. `wait-for-sms` polls for a verification SMS to that number → outputs `{code: "123-456"}`
3. `json-rpc verify` sends the code to signal-cli to complete registration

The YAML declares this with `${select-number.number}` and `${verification.code}` — step outputs captured into a flat map with dot-qualified keys. The `capture` parameter on a step names its namespace: `wait-for-sms` with `capture: verification` writes its outputs as `verification.code`, `verification.from`, etc.

![Variable flow through Signal registration](images/variable-flow-signal.svg)

The interpolation is straightforward regex replacement — `${x.y}` expressions resolved against the flat context map. Unresolved expressions pass through unchanged, which lets the step itself decide whether to handle or fail them. No special syntax beyond what the YAML already uses.

## Goal pruning mid-execution

A pre-flight sequence might contain steps for goals that are already satisfied by the time execution reaches them. If you already have an SMS-capable provider running, the `sms-receive` goal's steps are wasted work.

After each successful step, the executor re-evaluates remaining goals through the `ConditionProbeEvaluator`. If a goal's `satisfiedWhen` probes now pass, every remaining step for that goal is skipped. The satisfied set is memoised across the loop — no goal is re-evaluated after it's been marked done.

This is the same evaluator that `GoalBackedPreFlight` uses at planning time, but applied again at execution time. Planning-time pruning catches goals that were satisfied before execution began. Execution-time pruning catches goals that became satisfied because an earlier step succeeded.

## Intervention pauses

Some steps can't be fully automated. Signal registration sometimes hits a CAPTCHA challenge that needs a human to solve. The goal YAML handles this with an `on-failure` decorator:

```yaml
- json-rpc:
    method: register
    params:
      account: "${number}"
  on-failure:
    request-intervention:
      reason: "Signal registration blocked — possible CAPTCHA required"
```

`GoalPreFlightAdapter` now extracts this `on-failure` block into a `FailureHandler` on `PreFlightStep` — a cross-repo change to the desiredstate adapter. When the executor hits a failure on a step with a `request-intervention` handler, it submits the intervention to `InterventionService` and returns `InterventionRequired` with the remaining steps and accumulated variable context. The caller can resume later via `executor.resume(remainingSteps, variables)` after the intervention is resolved.

![Execution loop](images/preflight-execution-loop.svg)

## The result model

The executor returns a sealed `ExecutionResult` — `Completed`, `Failed`, or `InterventionRequired`. Each variant carries the full variable context at the point it stopped. `InterventionRequired` also carries the remaining steps, forming a resumption snapshot that the caller stores and passes back to `resume()` once the intervention is cleared.

The sealed hierarchy means the caller's switch is exhaustive — the compiler enforces that all three outcomes are handled. No status enum with nullable fields, no callback interfaces.

## What this opens up

The setup wizard UI (#427) can now drive the full Signal registration flow end-to-end: resolve the goal chain, present each step to the user, execute it, show the result, handle the intervention pause, and resume. The executor is a plain Java class with constructor-injected dependencies — no CDI required, testable without a container. The API surface (#428) can expose it via GraphQL without additional wiring.
