---
layout: post
title: "Same Starting Line"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [generation-pipeline, extraction, parity, personality]
---

# Same Starting Line

The Java generation pipeline has been chasing the Python extraction pipeline's numbers for weeks. Today I realised the comparison was rigged — not deliberately, but structurally.

The Java engram we'd been benchmarking came from BioML files covering one life period. The Python engram came from processing the full biography — all 26 passages, every chapter of Darwin's life. We were comparing a one-period sketch against a full-life portrait, then filing issues about the gap. The gap was real but the diagnosis was wrong: not a pipeline deficiency, a content coverage difference.

The fix was simple once named: run both pipelines from the same starting line. Same 26 passages, same biography text. Then measure.

## What we actually built

Three pieces fell into place once the comparison question was settled.

**Personality compilation.** The BioML format already had a `@personality` block — the parser handled it, but the compiler ignored it. We wired `BiomlCompiler` to map disposition axes and AMPD facets through `CognitiveDerivationEngine`, register the result, and let CAPS initialise. A five-axis personality profile now flows from authored BioML data straight into the cognitive defaults that shape every downstream gestation phase.

![Personality compilation flow](images/2026-12-23-personality-flow.svg)

**Goal extraction.** The extraction prompt listed eight entity types. Goals weren't among them. The Python pipeline extracted 187 goals from Darwin's biography — 42% of all entities — plus 190 `pursues` edges linking people to their aims. We added `GOAL`, `PSYCHOLOGICAL_STATE`, and `BEHAVIORAL_PATTERN` to the type list, with explicit extraction guidance explaining what qualifies as each. Goals appeared immediately, though at lower density than Python's rate.

**Dedicated edge extraction.** A single prompt asking for entities *and* relationships produces fewer relationships than separate, focused prompts. We added `parseEdges()` — a per-passage call after entity extraction, with its own prompt focused purely on finding connections between already-known entities. The prompt covers causal, temporal, social, spatial, goal-related, intellectual, organisational, and emotional relationship categories. Five passages produced 136 edges across 49 distinct types.

![Extraction pipeline flow](images/2026-12-23-extraction-flow.svg)

## What the numbers say

From five Darwin passages through the updated pipeline:

| Metric | Before | After |
|--------|--------|-------|
| Entity types | 8 | 11 (added GOAL, PSYCHOLOGICAL_STATE, BEHAVIORAL_PATTERN) |
| Goal entities | 0 | 2 |
| Edge extraction | Combined with entities | Dedicated per-passage prompt |
| Edges (5 passages) | ~30 | 136 |
| Edge type diversity | ~8 types | 49 types |

The edge improvement is the headline. Separating entity and edge extraction into distinct prompts nearly quintupled the edge count and produced six times the type diversity. The goal count is low — the prompt guidance needs iteration — but the type exists and the pipeline produces them.

## The comparison that matters

The full 26-passage run hasn't happened yet. When it does, it will be the first apples-to-apples comparison: same biography text, same passages, different extraction engines. Whatever numbers come out of that will be real parity data — not an artefact of content coverage differences.

The interesting question isn't whether the numbers match. It's whether the Java pipeline's architectural advantages — dedicated edge extraction, three-pass structure (entities → edges → enrichment), and BioML as a structured intermediate format — produce a qualitatively different graph. More edge types. Richer connectivity. Better convergence. The numbers might be lower and the graph might be better.
