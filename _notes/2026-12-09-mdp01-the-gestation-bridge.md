---
layout: post
title: "The Gestation Bridge"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [inception, connectome, engram, cognitive-pipeline, world-snapshot]
series: issue-1338-inception-pipeline
---

# The Gestation Bridge

The extraction pipeline produces an engram. The cognitive pipeline consumes stores. Until today, nothing connected them inside neocortex — the only importer was `CorpusImporter` in mosaic's cognitive-workbench, written against an older format, in the wrong repository. The gap was real: 14 biography engrams sitting at 15/15 RICH, with no way to become a brain.

The last session built `EngramImporter` — a 12-phase pipeline that reads an `engram.json` and populates `MindMapStore`, `CaseMemoryStore`, and `CapsEngine` with nodes, edges, memories, enrichments, personality data, and trajectories. Plain Java, constructor-injected, testable with in-memory stores. That closed the import side of the gap.

This session closed the other side: the `InceptionPipeline` that takes populated stores and produces `connectome-0.json` — the inception connectome, day-0 brain state.

## What the pipeline does

Four stages, all non-LLM:

![InceptionPipeline stages](images/inception-pipeline-stages.svg)

**Import** runs the `EngramImporter`. The Darwin engram writes 234 nodes, 438 memories, enrichments for 42 entities, personality with PID-5 facets, and six trajectory types into the stores.

**CAPS initialisation** settles the CAPS topology with the imported personality weights. This happens inside `EntityEnrichmentPhase` during import — the personality data flows through `CognitiveDerivationEngine` to produce `PersonalityWeights`, which the CAPS engine uses to establish baseline activation levels.

**Consolidation** graduates the raw imported data into formed cognitive structure. `ExperienceConsolidationPhase` promotes experience memories into graduated beliefs in the COGNITIVE subgraph. `BehavioralSynthesisPhase` settles the CAPS topology per graduated experience and crystallises attractor nodes in the BEHAVIORAL subgraph — these are the agent's learned behavioural patterns. `GoalResolutionPhase` prunes, merges, and wires the goal dependency graph. All of this runs without an LLM — the engram data is already LLM-enriched by the extraction pipeline. The consolidation is pure computation over structured data.

**Capture** wraps the stores in a `CognitiveWorld`, calls `capture()` to produce a `WorldSnapshot`, computes a SHA-256 content hash, and returns a `Connectome` — the inception brain.

## The world capture bug

Claude's code review caught a real bug in the initial implementation. `assembleCore()` was only passing `mindMapStore` to the `CognitivePipelineBuilder`. The pipeline builder auto-registers world components: mindmap, memory, CAPS, defaults. But it only registers what it's given. The resulting connectome looked complete — the import counts were right, the SHA was present — but the `WorldSnapshot` was missing memory and CAPS state entirely. The restore test passed because it was comparing two equally incomplete captures.

The fix was straightforward: pass `capsEngine` to the builder and register the memory store as a world component directly. The completeness test now verifies all three stores are present in the snapshot.

## What I learned about determinism

I expected that giving every store deterministic IDs (`IdSource.sequence()`) and a simulated clock would produce identical connectomes from identical engrams. It doesn't — not yet. The restore test proves serialization round-trips perfectly (write → read → restore → capture → identical canonical output). But two independent runs from the same engram produce different canonical JSON.

The source of the non-determinism is somewhere in the `CognitionCore` agent snapshot. Even though no ticks run, the builder assembly touches orchestrator state through `ConcurrentHashMap`s whose iteration order isn't stable across instances. The in-memory store snapshots are sorted and deterministic — the stores aren't the problem. Filed as #1344 for investigation. Cross-run determinism is the replication guarantee: any system running the same engram should produce the same connectome with the same SHA. It's not there yet, but the building blocks are.

## The pipeline as composition

The design decision I'm most satisfied with is what `InceptionPipeline` *doesn't* contain. It has no domain logic of its own. It composes existing pieces — `EngramImporter` from `memory-seeding`, consolidation phases from `mindmap-intelligence`, `CognitiveWorld` from `cognition/world/` — and adds only the wiring and the builder. The consolidation factory (`InceptionConsolidationFactory`) is the same pattern as `LongitudinalConsolidationAccess` from the longitudinal tests: a public factory in the same package as the phases, reaching their package-private constructors.

This matters because the inception pipeline is the first step in a larger sequence. The AAJ quality review (#1342) will inspect what the pipeline produces. Quality scoring (#1343) will compare connectomes across subjects. If the inception pipeline had its own processing logic, those downstream consumers would need to understand it. Because it's pure composition, they only need to understand the stores — which they already do.
