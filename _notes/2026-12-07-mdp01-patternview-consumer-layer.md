---
layout: post
title: "Bridging the Pattern Data Gap"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [agent-viewer, patterns, api, gallery]
---

# Bridging the Pattern Data Gap

Mosaic's agent-viewer has fifteen pattern view components — supervisor, debate, voting, choreography, saga, decomposition, negotiation, coalition, normative, judgment, observation, summarisation, narrative, prompt optimisation, cognition, memory hygiene. Each renders a `PatternCategory` discriminated union that models the full shape of the engine's `PatternSpec` sealed interface. The types match. The views work. But every one of them has been running on static YAML fixtures because there's no API to fetch real pattern data.

The gap isn't in the types or the rendering — it's in the plumbing between the engine and the browser.

## What we built

A `PatternSource` interface in mosaic-core with two implementations:

```typescript
export interface PatternSource {
  fetchPattern(caseDefId: string, patternName: string): Promise<PatternCategory>;
  fetchPatterns(caseDefId: string): Promise<PatternCategory[]>;
}
```

`PatternClient` calls the engine's REST endpoint (once it exists). `MockPatternClient` returns fixtures from an in-memory map. Both implement the same interface, so the consumer doesn't know or care which one it's talking to.

![PatternSource data flow](images/pattern-source-data-flow.svg)

The `PatternClient` takes an injected `fetch` function — no global mocking in tests, and downstream apps get a natural extension point for auth headers or request tracing without subclassing anything.

## The gallery toggle

The agent-viewer gallery now has a source toggle: Fixtures (default) or Live API. Switching sources re-renders all eighteen pattern sections through `patternSource.fetchPattern()` with a YAML fallback. In Fixtures mode, `MockPatternClient` returns the same data the gallery has always used. In Live API mode, `PatternClient` calls the engine — with a connection dot that goes red when the server isn't reachable.

The toggle isn't just a demo feature. It's the proof that the `PatternSource` contract works end-to-end: the same components render identically regardless of whether the data came from a static map or an HTTP response. When engine#1430 lands the server-side `PatternView` projection, the gallery becomes the first real integration test.

## Why PatternClient and not DataSourceController

The platform's `DataSourceController` from pages handles the full data lifecycle — loading states, error recovery, declarative YAML config. It's the right tool for production page composition. But the engine endpoint doesn't exist yet. Building a `DataSourceController` sourceFactory for an API that hasn't shipped would mean designing the integration around an interface we can't test. `PatternClient` is thin enough to prove the shape and throw away if the real integration needs something different.

## The engine side

I filed [engine#1430](https://github.com/casehubio/engine/issues/1430) for the Java-side work: a `PatternView` record in `io.casehub.api.view` that projects `PatternSpec` data into the shape mosaic already expects. The projection follows the same pattern as `CoordinationPipelineProjection` → `CoordinationPipelineView`. The mosaic types don't need to change — they were designed from the engine's `PatternSpec` to begin with.

The interesting constraint is that `PatternCategory` is a discriminated union on two axes: `category` (orchestration, deliberation, perception, communication, governance, optimisation, social, playbook) and `type` within each category. The engine projection needs to preserve both discriminants so the client-side switch statement in `agent-viewer.ts` routes to the correct view component. A flat DTO that collapses the hierarchy would break the rendering dispatch.
