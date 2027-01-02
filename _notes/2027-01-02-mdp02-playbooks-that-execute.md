---
layout: post
title: "Playbooks That Execute"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [mcp, plugin-catalog, mvel, playbooks, caching]
series: issue-309-unified-typed-plugin-catalog
---

# Playbooks That Execute

The previous entry got step primitives executing through the MCP catalog. That left LLM-authored playbooks — scripts created at runtime via `PlaybookDomain` — still hitting the `NoOpPluginExecutor` wall. The manifest was registered, the tool was projected, the LLM could see it in its tool list. Calling it threw "No executor available for format: mvel."

`MvelPluginExecutor` closes that gap. Same `@ApplicationScoped` pattern as `StepPluginExecutor`, same `supports()` dispatch: `ContentMode.STORED` and format `mvel`. The interesting decisions were in compilation and caching.

## MVEL3 Block Semantics

MVEL3 is a ground-up rewrite with an ANTLR4 parser and a transpile-to-Java compilation model. The syntax looks like Java but isn't — and one difference bit us immediately. A block that ends with a bare variable reference:

```java
String greeting = "Hello " + name;
greeting;  // ← not a valid Java statement
```

compiles to Java source that javac rejects. MVEL2 treated the last expression in a block as an implicit return value. MVEL3 requires explicit `return`:

```java
String greeting = "Hello " + name;
return greeting;
```

The generated Java code goes through the JDK's in-memory compiler. A bare `greeting;` becomes `greeting;` in the generated Java — which is not a statement. The error surfaces as a `KieMemoryCompilerException` from the generated `GeneratorEvaluator__.java`, not from the MVEL parser itself, which makes it harder to diagnose on first encounter.

This matters for the platform because LLM-authored playbooks are MVEL3 scripts. Any agent documentation or prompt that teaches an LLM to write playbooks needs to include the `return` requirement. An LLM trained on MVEL2 examples will produce scripts that parse but fail to compile.

## Caffeine Over ConcurrentHashMap

The compiled evaluator needs caching — MVEL3 compilation involves parsing, transpiling to Java, and JDK compilation. My first instinct was a `ConcurrentHashMap<PluginIdentity, Evaluator>` keyed by identity. Identity is name + version, semantically immutable: same identity always means same script. No invalidation needed.

The counterargument was simple: any cache should have an eviction policy. A deleted playbook's compiled evaluator stays in a `ConcurrentHashMap` forever. "This cache is small" is how every unbounded cache starts.

Caffeine is already on the platform via the Quarkus BOM. The configuration is minimal:

```java
Caffeine.newBuilder()
    .maximumSize(256)
    .expireAfterAccess(Duration.ofHours(1))
    .build();
```

Size-bounded, access-based expiry, no manual invalidation. Deleted playbooks evict naturally when the access TTL expires. The overhead is negligible for something called on MCP tool invocations, not in a tight loop.

## The Loop Closes

With `MvelPluginExecutor` in place, the full lifecycle works end-to-end: an LLM creates a playbook via `PlaybookDomain.create()`, the manifest is registered in the catalog, `McpCatalogProjection` projects it as an MCP tool, and when invoked, `MvelPluginExecutor` loads the script from `PlaybookStore`, compiles it via MVEL3, and returns the result. The integration test verifies the whole chain — store a script, register the manifest, invoke the tool, check the response contains the computed value.

This was the last item in the unified typed plugin catalog queue. What started as a desiredstate bridge in issue 309 expanded into a full SPI, a catalog, an MCP projection layer, and now two executor implementations spanning compiled Java steps and runtime MVEL scripts. The platform can host plugin capabilities that agents discover and invoke without any per-plugin wiring.
