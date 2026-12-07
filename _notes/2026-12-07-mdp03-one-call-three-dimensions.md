---
layout: post
title: "One Call, Three Dimensions"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [routing, vocabulary, disposition, interaction-type, spi]
---

# One Call, Three Dimensions

The [previous entry](2026-12-07-mdp01-the-feature-nobody-uses.md) laid out the problem: eidos has vocabulary-grounded subsumption matching, epistemic domain scoring, interaction type vocabularies, and disposition-sensitive identity — and consumers barely use any of it. Qhorus calls `find()` + `select()`. Agency does `"collaborative".equals(actual)`. Both work fine without touching the vocabulary system.

The gap isn't capability. It's composition. The primitives work; nobody wants to wire them together.

## The facade

`AgentRouter` is a single entry point that bakes in three-dimensional matching — capability × interaction type × disposition — behind one call. A consumer that previously wrote:

```java
var query = AgentQuery.byCapabilityAndDomain("code-review", "java", tenancyId);
var matches = registry.find(query);
var selection = selector.select(matches, SelectionContext.of(tenancyId, "code-review", "java"));
```

Now writes:

```java
var result = router.route(AgentRoutingRequest.builder()
    .tenancyId(tenancyId)
    .capability("code-review")
    .interactionType("query")
    .taskDomain("java")
    .preferDisposition(DispositionAxis.AUTONOMY, "autonomous")
    .build());
```

One call. Three dimensions. Full metadata on what drove the selection.

![Routing pipeline](images/routing-pipeline.svg)

## What the pipeline actually does

The interesting design decisions are in the filtering semantics, not the wiring.

**Interaction type filtering uses vocabulary subsumption but only passes Exact and Plugin matches.** An agent declaring `directive` passes when you request `query` — because `directive` subsumes `query` in the Searle hierarchy (the agent can handle query and more). But an agent declaring `query` does *not* pass when you request `directive` — Specialization means the agent handles only a subset. This asymmetry mirrors how capability matching already works in OWLS-MX.

**Disposition filtering is the opposite: Specialization passes.** If I request `"cooperative"` and the agent declares `"collaborative"` (which specializes cooperative), the agent IS cooperative — just more specifically. Filtering it out would be wrong. The asymmetry between interaction types and disposition is semantically correct but non-obvious, and I had to make it explicit in the spec after the design review caught it.

**Absent fields pass in both cases.** An agent that doesn't declare `supportedInteractions` on its capabilities passes interaction type filtering — absence means "supports anything" (open-world assumption). An agent that doesn't declare a value on a requested disposition axis also passes, with `null` in the metadata to distinguish "not declared" from "matched." This is consistent across the pipeline and consistent with how eidos treats absent fields everywhere else.

## EffectiveAgentResolver in the loop

One thing the design review caught that I'd missed entirely: the original pipeline called `AgentRegistry.find()` and then filtered on disposition values from the raw descriptors. But `EffectiveAgentResolver` applies identity overlays — including `DispositionOverlayAdapter`, which can modify disposition values at runtime based on lived experience. Without resolving effective descriptors first, an overlay that changes an agent's autonomy from `"guided"` to `"autonomous"` would have zero effect on disposition-filtered routing.

The fix is step 2b in the pipeline: after `find()`, before any filtering, apply `effectiveAgentResolver.applyOverlays()` to every match. This required making `applyOverlays` public — it was private, only called internally by `resolve()`. The router already has descriptors from the registry; re-querying via `resolve()` would be N+1 queries for no reason.

## `routeAll` and type safety

The two methods — `route()` and `routeAll()` — share the filtering pipeline but diverge at the end. `route()` feeds survivors into `AgentSelector.select()` for trust scoring and diversity bonus. `routeAll()` stops after health filtering and returns `AgentRoutingCandidate` records.

`AgentRoutingCandidate` is deliberately *not* part of the `AgentRoutingResult` sealed hierarchy. The temptation was to make it a fourth variant, but that creates dead switch arms: a consumer calling `route()` would need to handle `Candidate` even though it can never appear. Keeping them separate means `route()` returns `Routed | NoneAvailable | Escalated` with no dead branches, and `routeAll()` returns a plain list of candidates.

## What this opens up

The facade is purely additive — existing consumers using `AgentRegistry` and `AgentSelector` directly still work. But the migration path is clear: one method call replaces four, and you get interaction type and disposition matching that most consumers would never have wired up themselves.

The next piece is #289 — an A2A Agent Card bridge that renders `AgentDescriptor` as a machine-readable card with the routing signals that the facade now surfaces. The router provides the query side; the card provides the advertisement side. Between them, agents can find each other by what they can do, how they interact, and who they are.
