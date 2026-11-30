---
layout: post
title: "All Blocking Steps Are Waiting"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [playbook-runner, spi, yaml-step-runtime, wait-state, intervention]
---

# All Blocking Steps Are Waiting

The playbook runner already has several ways to block: `barrier` waits for named steps to finish, `quorum` waits for N-of-M, `signal` waits for an external event. Each of these is a structural key under `await` in the YAML, but until now they were the only resolution mechanisms available. If a playbook needed to pause for human approval, an agent decision, or an external callback, the author had to wire up signals and notifications manually — a coordination exercise where the actual business intent was "stop here and wait for someone to say yes."

The design insight that shaped this work: all blocking steps are fundamentally "waiting." The sub-key says *what for*. `signal` waits for an event. `barrier` waits for dependencies. And now `intervention` waits for an external resolution — a human, an agent, a webhook, whatever the provider wants to wire up.

```yaml
- await:
    intervention: deploy-approval
    description: "Approve deployment to ${var.environment}"
    context:
      environment: production
      version: "${var.version}"
  timeout: 24h
  name: deploy-gate
  capture: approval
```

The `intervention` sub-key identifies the resolution mechanism. The `WaitProvider` SPI does the actual blocking — it receives a `WaitRequest` with the name, resolved description, context map, and optional timeout, then returns one of three outcomes.

## The SPI

`WaitProvider` is a `@FunctionalInterface` with a single method: `await(WaitRequest) → WaitResult`. The result is a sealed interface:

```java
public sealed interface WaitResult {
    record Completed(Map<String, Object> payload) implements WaitResult { ... }
    record TimedOut(String name) implements WaitResult {}
    record Cancelled(String name, String reason) implements WaitResult {}
}
```

`Completed` carries a payload map that becomes the step output — available downstream via `capture:`. `TimedOut` and `Cancelled` both fail the step with distinct category codes, so downstream error handling can discriminate between "nobody responded" and "someone said no."

The provider is deliberately agnostic. It blocks until resolution and returns. What happens during the block — polling a database, holding a WebSocket connection, waiting on a CompletableFuture — is entirely the provider's concern. The playbook runner doesn't know or care.

## Wiring Through the Stack

![Await step flow through the system](images/await-step-flow.svg)

The `await` key enters the Walker as a structural type alongside `block`, `parallel`, `try`, and the others. Walker parses the sub-map, validates that `intervention` is present, and produces an `AwaitStep` record in the sealed `ResolvedStep` hierarchy. That record flows through `StructuralStepEvaluator.evaluateAwait()`, which resolves `${var}` references in the description and context values before building the `WaitRequest`. The evaluator extracts timeout from the step's decorator map (same `DurationParser` path as barrier and quorum) and passes everything to the provider.

`PlaybookRunnerCore` accepts the `WaitProvider` as a constructor parameter and passes it through to the evaluator via `withWaitProvider()` — the same immutable-copy pattern used for `withListener()` and `withCaptureCollector()`. When no provider is configured, the evaluator returns a fail-closed result with a `"no-provider"` category. The step fails clearly rather than hanging.

## What This Opens Up

The immediate use case is human-in-the-loop approval gates — "pause the case, notify someone, wait for their response, carry the response payload forward." But the SPI is generic enough for agent gates (ask an LLM to review and decide), external webhook callbacks (register a callback URL, block until it fires), or polling-based integrations (check a third-party system until a condition is met).

The `capture:` decorator means the provider's response payload flows into the playbook's variable space. An approval gate that returns `{ "approved": "true", "approver": "agent-1" }` makes those values available as `${approval.approved}` and `${approval.approver}` for subsequent steps. The playbook doesn't just pause — it carries the decision context forward.
