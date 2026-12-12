---
layout: post
title: "Not All Contradictions Are Equal"
date: 2026-12-12
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [contradiction, merge-detection, generation-pipeline, entity-resolution, quality-gates]
---

# Not All Contradictions Are Equal

The `contradictionsDoNotIncrease` gate in `DarwinGestationTest` has been failing since alias-aware merge detection landed. Pre-gestation: 123 contradictions. Post-gestation: 547. The gate says contradictions must not increase during gestation. It was right to fail — but it was measuring the wrong thing.

## The Merge Problem

Alias-aware merging (#1359) finds more candidates by matching node name parts as aliases. When "C. Darwin" merges with "Charles Darwin", every edge from both nodes lands on the survivor. If both had `influenced-by` edges to different targets — Lyell from one, Humboldt from the other — the merged node has both. The contradiction detector flags this because it counts *any* edge type with multiple targets.

But `influenced-by` is multi-valued. Darwin was influenced by both Lyell and Humboldt. That's not a contradiction — it's correct data that happened to live on two separate nodes before the merge.

The real contradictions are singleton-cardinality types: `born-in`, `died-at`, `nationality`, `buried-at`. Nobody is born in two places simultaneously. When a merge creates `born-in → Shrewsbury` and `born-in → England` on the same node, that's a genuine problem.

![Contradiction classification after alias-aware merge](images/contradiction-classification.svg)

The numbers told the story instantly. Total multi-target edges went from 123 to 547 — an increase of 424, almost all from legitimately multi-valued relationships combining on merged nodes. Singleton contradictions: 1 before gestation, 1 after. Zero delta. The gate was drowning a stable signal in noise.

## Two Fixes

**The phase fix:** `ContradictionResolutionPhase` already resolves singleton contradictions via subsumption (if London is located-in England, keep the specific one) and LLM calls. But without an LLM — which is the case in tests — it had no fallback. After subsumption failed, it just moved on. I added confidence-based fallback: keep the highest-confidence edge, remove the rest. The `fallbackConfidenceResolution` method already existed — it was just unreachable from the no-LLM path.

**The gate fix:** The test now counts only singleton-cardinality contradictions. Multi-valued relationships having multiple targets after merges is expected behaviour, not a quality regression. The constant is shared — the test references `ContradictionResolutionPhase.SINGLETON_CARDINALITY_TYPES` directly, so if the set changes, the gate changes with it.

## Then: The Generation Pipeline

With the gate fixed, I moved to #1363 — designing the Java generation pipeline that replaces the removed Python extraction scripts. The existing stack handles everything downstream: `EngramImporter` populates stores from an engram.json, `InceptionPipeline` runs gestation, consolidation phases repair and crystallise. What's missing is the upstream step: raw text passages → populated stores.

![Two-pass generation pipeline architecture](images/two-pass-generation.svg)

The architecture is a two-pass system. Pass 1 (generation) processes each text passage through an incremental loop: scan with `SurfaceFormTrie` to find known entities, annotate unmatched proper nouns with Jaro-Winkler candidates, send the pre-annotated passage to `MindMapExtractor` where the LLM disambiguates rather than discovers, write results to stores, rebuild the trie. Each passage benefits from every entity the previous passages found.

The key new component is `PassageEntityAnnotator` — it composes the trie scan, the JW candidate matching, and a co-occurrence sliding window into a structured `AnnotatedPassage` that tells the LLM exactly what's already known. The LLM's job shrinks from open-ended entity discovery to constrained disambiguation: "is this 'Beagle' the ship HMS Beagle (similarity 0.85)?"

Pass 2 is gestation — the existing consolidation phases. `RetokenisationPhase` re-scans all memories with the full trie (catching what early sparse-trie passages missed), `MergeDetectionPhase` consolidates duplicates, and the rest crystallise the graph. The two-pass split is the fix for a fundamental tension: at generation time, the trie is sparse (you don't know the entities yet), so early passages have poor resolution. Gestation repairs this once the full vocabulary is established.

The design and implementation plan are written. Five tasks across four batches, in a new `generation-pipeline` module. Direct-to-store (no engram JSON intermediate), plain Java with constructor injection, structured passage list as input. The spec captures six design decisions — all quick picks with clear rationale. Next session starts building.
