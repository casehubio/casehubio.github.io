---
layout: post
title: "The Engram Knows What It Doesn't Have"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognitive-extraction, pipeline-quality, measurement, engram]
series: issue-577-napoleon-corpus-import
---

# The Engram Knows What It Doesn't Have

Continued from [The Author Doesn't Know What They Left Out](2026-12-06-mdp01-the-author-doesnt-know-what-they-left-out.md).

The last session found that every biography shared the same blind spots — habituation thin across all five, cognitive distortions absent in three. But "thin" was a subjective judgment. I hadn't measured anything. This session started with a question: what does the data actually say?

## The measurement

I wrote analysis scripts against all five engrams. The first surprise was what looked healthy:

| Dimension | Frida | Napoleon | Darwin | Atticus | Marcus |
|-----------|-------|----------|--------|---------|--------|
| PAD | 247/256 | 325/327 | 386/386 | 371/376 | 284/284 |
| OCC emotions | 184/256 | 234/327 | 277/386 | 266/376 | 216/284 |
| Habituation | 184/256 | 234/327 | 277/386 | 266/376 | 216/284 |

Habituation populated on 70%+ of memories. So coverage.py would report it green. Field present? Yes. Field meaningful? That's a different question.

I checked what the habituation field actually contains. Every entry looks like this:

```json
{"novelty": "familiar", "habituation_score": 0.3, "echoes": "Early exposure to parental emotional burden..."}
```

It's a point estimate. "Is this memory familiar?" Per memory, in isolation. What habituation actually means — how did the response to the same stimulus change across multiple exposures — isn't captured at all. Zero trajectories across all five corpora. The field is populated and hollow.

## The assembly bug

The second surprise was worse. I checked whether belief extraction, expectation violation, and belief entrenchment reach the engram. They don't. Zero across all five corpora.

Then I checked the enriched intermediates:

```
Enriched intermediate (Frida): 126 items
  belief_extraction: 123
  expectation_violation: 90
  belief_entrenchment: 101
```

123 out of 126 memories have beliefs extracted. The enrichment LLM does the work. The assembly script drops it. The carry-forward whitelist at `assemble_corpus.py:1471` explicitly names which fields to keep — and `belief_extraction`, `expectation_violation`, `belief_entrenchment`, and `caps_training_labels` aren't on it. Three structured cognitive dimensions, extracted and silently lost.

## Four dimensions with no extraction field

The measurement also showed that four of the fifteen cognitive richness dimensions don't have structured extraction fields at all:

| Dimension | What exists | Signal in memory text |
|-----------|-------------|----------------------|
| Defense mechanisms | Nothing | Frida: 4, Napoleon: 21 |
| Moral reasoning | Nothing | Frida: 1, Atticus: 187 |
| Theory of mind | Nothing | 0–3 across all five |
| Cultural context | Nothing | 6–21 across all five |

These dimensions live in the text of memories but have no structured output. The enrichment prompt has 18 extraction sections — PAD, OCC, SEC, action tendencies, sub-thoughts, cognitive distortions, and so on. These four simply aren't asked for.

The question was whether keyword matching or NLP could detect them post-extraction. I thought it through from first principles and concluded no. The language variation in biographical prose is situational, not linguistic — "she retreated into her painting" is sublimation without ever saying "sublimation." Keywords can't cover that variation space. And the LLM is already reading every memory during enrichment. Adding four more structured fields to an existing 18-field prompt is marginal cost. The LLM is the right detection mechanism. NLP might add value later as a verification gate — checking whether an LLM-extracted classification is actually supported by the source text — but that's a different problem. I filed #1297 to revisit it.

## The architectural gap

The pipeline has a missing step. It does per-memory enrichment, then assembly. Dimensions that are inherently per-memory (PAD, OCC emotions, SEC appraisal) work fine. Dimensions that are inherently cross-memory — habituation trajectories, defense mechanism patterns, belief evolution, theory of mind development — have nowhere to live. No pipeline step groups memories by stimulus type or entity and derives patterns across them.

## The plan

Seven new issues, one spec document, a clear execution order. Fix the known bugs first (assembly whitelist, arousal compression, trait assignment). Then build the richness scorer to baseline all five engrams. Then add the four missing extraction fields and the cross-memory synthesis step. Then improve the authoring methodology based on what the measurement says is thin. Then validate the three-agent pipeline on one biography before running all five.

The spec is at `docs/specs/pipeline-quality-overhaul/2026-12-06-pipeline-quality-overhaul-design.md`. The execution order puts measurement before fixes, fixes before new capabilities, and new capabilities before authoring improvements. Bottom-up: you can't fix what you can't measure.

## What this changes about #1294

The re-authoring of all five biographies was next in the queue. It still is — but now it has a gate. The pipeline has to be able to extract depth, not just populate fields, before we re-author. Running the three-agent pipeline against biographies that feed into a pipeline with zero habituation trajectories and three dropped dimensions would produce engrams with the same holes.

The overhaul is 8–10 issues of work. When it's done, every cognitive richness dimension will have a structured extraction field, a cross-memory synthesis step will derive trajectories, and an automated scorer will tell us whether the engram is thick or thin before we declare it done.
