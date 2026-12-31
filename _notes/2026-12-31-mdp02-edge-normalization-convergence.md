---
layout: post
title: "Edges Get Their House in Order"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [gestation, consolidation, edge-normalization, convergence, pipeline-parity]
---

The pipeline audit (#1507) left behind a list of fourteen gaps between the Python and Java biographical pipelines. Two of them closed today, and they turned out to be more connected than the issue titles suggest.

## The normalization gap

The Python pipeline's `assemble_engram.py` does a surprising amount of edge cleanup during assembly — eight type aliases mapped to canonical forms, a five-strategy cascade for resolving dangling endpoints, inverted parent-of detection, symmetric edge dedup, and per-biography factual corrections from YAML. The Java pipeline had none of this. `EdgeInferencePhase` creates new edges via LLM, and `MergeDetectionPhase` deduplicates entities, but nobody was cleaning up the edges those phases produce.

We built `EdgeNormalizationPhase` at priority 165 — slotted between merge detection (160) and recurring thought detection (170). Five operations, all deterministic, no LLM calls:

1. **Type normalization** — eight mappings ported from the Python pipeline (`depicts-concept` becomes `embodies`, `pursued` becomes `pursues`, and so on). The LLM generates non-canonical types often enough that this isn't cosmetic.

2. **Inverted parent-of detection** — a heuristic from the Python pipeline: if a `parent-of` edge points to someone whose name contains "mother," "father," or "parent," the edge is backwards. Crude but effective for biographical data where the LLM sometimes gets directionality confused.

3. **Symmetric edge dedup** — `married-to`, `affair-with`, `sibling-of` are symmetric relationships. The LLM tends to generate both A-to-B and B-to-A. Keep one, remove the duplicate.

4. **Directional duplicate dedup** — after merge detection redirects edges from merged-away nodes, you can end up with two identical edges between the same pair. First-seen wins.

5. **Edge corrections** — an `EdgeCorrections` record that accepts match rules (by type, source name, target name) with retype or remove actions. The same format the Python pipeline's `edge-corrections.yaml` uses.

The design choice worth noting: we didn't use the existing `TermNormalizer` SPI (stemming, WordNet, phonetic matching). Edge type normalization is a fixed vocabulary mapping, not morphological equivalence. Different problem, simpler solution.

![Edge normalization pipeline — five operations in sequence](images/edge-normalization-flow.svg)

## The convergence trick

The second issue (#1511) turned out to be three lines of logic change and a config field. The gestation loop was calling `phase.run()` (void) in a fixed-count loop — three passes, always. `PhaseOutcome.structuralMutations()` already existed and already excluded `nodesUpdated` (which `SchemaDiscoveryPhase` reports as ~275 every pass, forever, because it overwrites schema properties even when values haven't changed). But nobody was checking the number.

We switched to `runWithOutcome()`, sum the structural mutations per pass, and break when they hit zero. `GestationConfig.adaptiveConvergence` defaults to `true`. The fixed count stays as a ceiling. One log line per pass for observability.

The interesting part is the design relationship between the two issues. Edge normalization is a phase that modifies edges — it produces structural mutations on its first pass and zero on subsequent passes. Adaptive convergence is what stops the loop when all phases, including edge normalization, have converged. The first issue creates work that the second issue's mechanism detects and terminates on. They were filed as independent issues but they're really two sides of the same coin: a phase that changes things, and a loop that knows when things have stopped changing.

![Convergence — structuralMutations per pass](images/convergence-profile.svg)

## The dual wiring discovery

One thing surfaced that we didn't expect: `EdgeNormalizationPhase` is auto-discovered by CDI for the runtime cognitive pipeline (`ConsolidationScheduler`), but the biographical gestation pipeline (`GenerationPipeline.runGestation()`) has a hardcoded list of 29 phases. The new phase isn't in that list. `PipelineFlowTest` passed because it tests the CDI path, not the hardcoded one.

Filed #1539 for the wiring fix. It's a one-liner once someone adds a factory method, but it's the kind of gap that would silently mean edge normalization runs in the runtime pipeline and not during biography generation — exactly the opposite of what we intended.
