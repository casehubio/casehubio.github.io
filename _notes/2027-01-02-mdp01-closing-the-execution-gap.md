---
layout: post
title: "Closing the Execution Gap"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [mcp, plugin-catalog, step-engine, spi, testing]
series: issue-309-unified-typed-plugin-catalog
---

# Closing the Execution Gap

Yesterday's entry left an honest confession: the catalog-projected MCP tools were registered and discoverable, but calling one got you "no executor available for format: java." The infrastructure was complete. The dial tone was there. Nobody could make a call.

Today we closed that gap.

## The @DefaultBean Displacement Trick

The obvious CDI approach would be `@Alternative @Priority(10)` on `StepPluginExecutor` to beat `NoOpPluginExecutor`. We went with plain `@ApplicationScoped` instead — and the reason matters for extensibility.

`NoOpPluginExecutor` is `@DefaultBean`. A default bean yields to *any* non-default bean of the same type. When `StepPluginExecutor` appears on the classpath as `@ApplicationScoped`, CDI excludes the no-op entirely from `Instance<PluginExecutor>` iteration. No priority arithmetic. No ordering surprises.

The real payoff comes when a second executor arrives — say, `MvelPluginExecutor` for LLM-authored playbooks. Both are `@ApplicationScoped`. Both appear in `Instance<PluginExecutor>`. The handler iterates them, each executor's `supports()` claims its format, and the first match wins. The no-op stays displaced because non-default beans exist.

![Executor Dispatch Chain](images/executor-dispatch-chain.svg)

Had we used `@Alternative @Priority`, adding a second executor would mean reasoning about priority ordering between alternatives. With `@DefaultBean` displacement, each executor just declares what it handles. The dispatch is in `supports()`, not in CDI metadata.

![DefaultBean Multi-Executor](images/defaultbean-multi-executor.svg)

## The Executor Itself

`StepPluginExecutor` bridges two registries that serve different purposes. `PluginCatalog` maps plugin identities to manifests — it's the catalog's view of what exists. `PluginRegistry` maps step action names to `Definition` objects with executable `Action` functions — it's the step engine's view.

The bridge is the identity name. A manifest registered as `rest-call` in the catalog has a `Definition` registered as `rest-call` in the step registry. The executor resolves the definition, calls `action.execute(params, serviceRegistry)`, and translates the sealed `Result` back to an `Object` for JSON serialization.

```java
public Object execute(PluginManifest manifest, Map<String, Object> params) {
    var definition = pluginRegistry.resolve(manifest.identity().name())
        .orElseThrow(() -> new IllegalArgumentException(
            "No step definition for: " + manifest.identity().name()));

    Result result = definition.action().execute(params, serviceRegistry);

    if (result.isSkipped()) return Map.of();
    if (!result.isSuccess()) {
        var failure = (Result.Failure) result;
        throw new RuntimeException("Step failed: " + failure.message());
    }
    return result.output();
}
```

The `supports()` filter is deliberately narrow: `ContentMode.REFERENCED` and format `"java"`. Step primitives are Java code referenced by name, not MVEL scripts stored as content. Future executors claim their own content modes.

## Testing the Untestable Lambda

The handler lambda inside `McpCatalogProjection.registerWithToolManager()` was the one piece with zero coverage. It captures the manifest in a closure, iterates executors, serializes the result — all inside a lambda passed to `ToolManager.setHandler()`. No seam to test through.

The solution was `StubToolManager` — a test double that implements `ToolManager`, captures the handler function on `register()`, and exposes an `invoke(toolName, args)` method that calls it directly. The handler thinks it's running inside the MCP server. The test controls both inputs and assertions.

This let us verify the full dispatch chain in a unit test: executor selection via `supports()`, JSON serialization of successful results, error responses for unsupported formats, error responses for runtime exceptions, and the chain skipping non-supporting executors to find the first match.

## The Integration Test

The unit tests verify individual components. The integration test verifies they compose correctly — that `McpCatalogProjection` wired to `StepPluginExecutor` wired to a `PluginRegistry` with real `Definition` objects produces the right tools with working handlers.

No CDI container needed. We manually assembled the object graph — `StubPluginCatalog`, `DomainModelRegistry`, `StubToolManager`, `CompositePluginRegistry`, `MapServiceRegistry`, `StepPluginExecutor` — and tested the full lifecycle: register a manifest and its step definition, fire startup, verify the tool appears, invoke it, verify the result, deregister, verify removal.

The test covers what CDI would give us (correct wiring) without what CDI would cost us (boot time, extension dependencies, MCP server infrastructure). If the wiring is wrong, this test breaks.

## What This Opens Up

Step primitives — `rest-call`, `send-email`, `assert`, `process` — are now directly callable as MCP tools. An agent sees `step_rest_call` in its tool list, calls it with `{"url": "...", "method": "GET"}`, and gets back `{"status-code": 200, "body": "..."}`. No playbook authoring, no orchestration layer, no step engine session. Just a direct function call.

The next executor in line is `MvelPluginExecutor` for LLM-authored playbooks — scripts written by agents during a session, registered in the catalog, and immediately callable by other agents. The displacement pattern is ready for it. The test infrastructure is ready for it. The handler dispatch is ready for it. It just needs to exist.
