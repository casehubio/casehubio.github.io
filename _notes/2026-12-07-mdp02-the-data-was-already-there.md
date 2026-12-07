---
layout: post
title: "The Data Was Already There"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [patterns, api, projection, sealed-interfaces]
---

# The Data Was Already There

The engine has had pattern data since the agency module shipped. `PatternDefinition` — a sealed interface with nine subtypes — holds every field a pattern needs: routing strategy, termination conditions, agent refs, governance, judgment, the lot. Supervisor, debate, loop, swarm, conditional, HTN. All of it, fully typed, sitting inside `PatternWorkerFunction` on every worker that carries a pattern.

The front-end couldn't see any of it.

`WorkerView` — the projection that turns a `Worker` into something the API serves — was projecting four flat fields: name, capabilities, description, definitionRef. The pattern was invisible. Mosaic's agent-viewer package had fifteen pattern view components waiting for data, running on static YAML fixtures because there was no endpoint to call.

## The taxonomy mismatch

The interesting problem wasn't the projection itself — it was the structural mismatch between how the two sides type their data.

Java types patterns by *what they are*: `PatternDefinition.Supervisor`, `PatternDefinition.Debate`, `PatternDefinition.Swarm`. Nine subtypes of a sealed interface, discriminated by class.

The front-end types patterns by *category*: orchestration, deliberation, perception, social, governance, communication, optimisation, playbook. A discriminated union on `category` + `type`, where each category carries different fields.

These don't map one-to-one. Supervisor, parallel, sequence, loop, HTN, swarm, and conditional all land in orchestration. Debate and voting land in deliberation. And six of the eight front-end categories have no `PatternDefinition` subtypes at all — perception data lives in `WorldDefinition`, social data lives in `CognitionDefinition`, both on agent-level YAML that the case-definition path can't reach.

![Pattern projection data flow](images/2026-12-07-pattern-projection-layers.svg)

The design decision: build the full eight-category taxonomy so the API shape is stable, populate what's reachable from `PatternDefinition` (orchestration, deliberation, governance bits, communication bits), and leave the rest as empty placeholders until agent-level data gets wired in. The API contract won't need breaking changes when that happens.

## The preserved spec

The subtler problem was that `PatternWorkerFunction` didn't actually carry the spec data. It compiled the `PatternDefinition` into an `ExecutionModel` — a runtime-ready form with resolved agent refs and compiled routing. The original fields (routing config, termination conditions, judgment triggers, branch definitions) were lost in compilation.

The fix was a small cross-repo change: deserialize the `PatternDefinition` from the raw JSON in `PatternWorkerFunctionProvider` and store it alongside the compiled model. One extra field on the record. The projection then reads it via `worker.function() instanceof PatternWorkerFunction pwf` and maps the sealed subtypes with exhaustive pattern matching — the compiler catches any future additions to the hierarchy.

## Subtype fidelity

A supervisor pattern and a swarm pattern look nothing alike. Supervisor has routing, aggregation, termination. Swarm has topology, experience replay, invocation policy, coordination model, decision scope, communication mode — seven fields that no other subtype carries. Loop has `maxIterations` and `exitCondition`. Conditional has branches. HTN has a recursive task tree.

The first implementation flattened all of this to common fields. The code reviewer caught it: the front-end has distinct components for each pattern type, and those components need the data that makes each type distinct. Projecting a swarm as if it were a supervisor defeats the purpose.

The fix was straightforward — `@Nullable` fields on `OrchestrationPatternView` for every subtype-specific field, populated only for the matching subtype. Twenty-seven view records in total, covering the full depth of the spec hierarchy down to governance sub-views (oversight, trust routing, attestation, CBR routing) and judgment (trigger types, caller types, agreement specs).

The projection itself is a single exhaustive `switch` over the sealed hierarchy. No reflection, no maps, no registration — just types.
