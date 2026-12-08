---
layout: post
title: "The Data Was Already There"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [hardening, signals, rest, sqlite, cdi]
---

# The Data Was Already There

Four separate hardening issues. Three code changes. One audit that turned out to be a no-op. The common thread: each fix was about honouring data that was already present but being mishandled.

## NaN Is Not a Number — and Shouldn't Be a Strength

The `Signal` record validates strength in `[0.0, 1.0]`. That check used `< 0.0 || > 1.0`, which is false for `NaN` because NaN comparisons always return false. A single `Double.isFinite()` guard before the range check closes it.

The more interesting fix was in `SignalRegistry.deposit()`. When a signal has decayed to near-zero effective strength but hasn't been formally expired, a new deposit would merge sources — combining the new agent's source with the original agent's source from the now-meaningless signal. Two agents depositing independently looks like consensus. We reset sources instead: a decayed signal gets fresh sources on reinforcement, and decayed signals are swept before the cap check so they don't block new deposits.

The review caught a subtle issue here. The sweep was happening inside a `ConcurrentHashMap.compute()` lambda, which violates the contract — `compute()` must not modify other entries of the same map. We moved the sweep before the `compute` call. The kind of thing that works fine in single-threaded tests and blows up under load.

## LLMs Don't Always Return Clean JSON

`WorkerAgentInvoker` and `LlmDecompositionStrategy` both called `MAPPER.readTree()` directly on the LLM response text. If the model wraps its JSON in markdown fences — ` ```json ... ``` ` — the parse fails. We extracted a `LlmResponseParser` utility that strips fences before parsing, and wired it into both call sites.

The decomposition strategy also had bare `stepNode.get("description").asText()` calls with no null check. If the LLM omits the field, that's an NPE. Steps with missing `capabilityName` now get skipped with a log rather than crashing.

## SQLite Typed Filters Were Lying

`SqliteTypedDataCollection.appendFilters()` had three problems. `EXISTS` and `IN` operators hit the `default -> {}` case — silently generating no comparison clause, so the filter had no effect. All values were bound via `toString()`, which breaks numeric comparisons because SQLite orders TEXT below INTEGER with no affinity coercion. And `CONTAINS` used unescaped `LIKE`, so a search for `100%` could match anything starting with `100`.

The fix implements `EXISTS` as `IS NOT NULL`, `IN` as a parameterised list (with a guard against empty collections), and typed binding that preserves `Number` and `Boolean` values. LIKE wildcards get escaped with a backslash escape clause.

We also set `maxLifetime(0)` on Hikari for in-memory SQLite connections. Hikari's default 30-minute lifetime means the connection gets recycled — and in-memory SQLite loses its entire database when the last connection closes. The replacement connection opens a fresh, empty database with no tables.

## REST Endpoints — Root Path and Pagination

`WritableLayerImpl.getPathInternal()` splits the path on `.`, but `".".split("[.]")` yields an empty array — an `ArrayIndexOutOfBoundsException` on the first access. The existing test deliberately asserted a 500 status code to document the bug. We handle `"."` and `""` as root paths returning the full store snapshot.

`CaseService.evaluateGoals()` was casting `runtime.query(caseId, ".")` to `CaseContext`, which it isn't — `query()` returns `Object`. With the root path now working, the cast would have failed at runtime. We switched to the `JsonNode` overload of `expressionEngineRegistry.evaluate()`, sidestepping the type issue entirely.

Pagination had `offset` treated as a page number rather than a row offset. And `hasMore` was hardcoded to `false` in `EventLogService`. Both now use the one-extra-row pattern to compute `hasMore` accurately.

The `IllegalStateExceptionMapper` was mapping every `IllegalStateException` — including internal ones from anywhere in the JVM stack — to 409 Conflict. We narrowed it to known state-transition messages and added a separate `IllegalArgumentExceptionMapper` for 400.

## The Audit That Was Already Done

The CDI event adapter audit (#1412) catalogued 26 production adapters. The core optimisation the issue described — eliminating the Vert.x event bus hop for `CaseContextChangedEvent` — was already implemented in `DirectDispatchRegistrar`. The `VertxEventDispatcher.dispatch()` method checks direct handlers first and short-circuits. The three remaining two-hop adapters (watchdog recovery, message signal bridge, alert observer) are all appropriate for their cross-module decoupling.

We wrote the classification document instead — which adapters use direct dispatch, which go through Vert.x, which use CDI async, and why. The rule for new adapters: if it's on the evaluation hot path and downstream serialization handles concurrency, register it direct. Otherwise, Vert.x gives you the virtual thread scheduling.

![Event dispatch: before and after](images/2026-12-08-dispatch-layers.svg)

The classification made explicit what the code already knew but hadn't documented: the dual-fire CDI pattern (sync + async) is correct, `@Observes` is not safe for the CREATED event path, and `registerDirect()` is the mechanism for eliminating hops on the hot path.
