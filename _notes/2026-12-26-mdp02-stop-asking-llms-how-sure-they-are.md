---
layout: post
title: "Stop Asking LLMs How Sure They Are"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, graduation, structural-evidence, confidence]
---

# Stop Asking LLMs How Sure They Are

The graduation scorer — the function that decides whether an experience memory earns a permanent place in a character's knowledge graph — was using the LLM's own confidence label as evidence. STATED, INFERRED, SPECULATED, each with a numeric value between 0 and 1. The formula trusted that number as a base probability and amplified it with corroboration.

The problem is simple: LLMs cannot self-calibrate. A "STATED" entity with confidence 0.9 might be a hallucination. A "SPECULATED" entity at 0.3 might be the most accurate thing in the extraction. The confidence taxonomy gives false precision — it looks like a measurement but it's closer to a coin flip with better formatting.

This came out of the pipeline design audit (F12). The fix: stop asking the LLM how sure it is. Use signals you can actually compute.

## What We Replaced It With

The noisy-OR formula stays. It has the right mathematical properties — diminishing returns, asymptotic approach to 1.0, monotonically increasing with evidence. We only changed what feeds into it.

![Before/after comparison of the graduation scorer formula](images/2026-12-26-scorer-before-after.svg)

The old base evidence was `memory.confidence().value()` — the LLM's self-report. The new base evidence is a weighted combination of two structural signals:

**Mention count** — how many memories across the corpus reference this entity by name. An entity mentioned in 8 different memories has stronger evidence of existence than one mentioned once, regardless of what confidence label the LLM attached.

**Relationship count** — how many edges this entity already has in the knowledge graph. An entity connected to five other entities has structural support that a novel, unconnected entity does not.

Both signals are computable from the graph and the memory store. Neither requires the LLM to introspect about its own reliability.

## Where the Signals Come From

`GraduationContext` — the record that carries scoring inputs — gained two fields: `mentionCount` and `relationshipCount`. The scorer reads them; it doesn't know or care how they were computed. That stays in `ExperienceConsolidationPhase`, which already has access to both the memory store and the MindMap.

The phase builds a mention cache at the start of each graduation pass — a full scan of experience memories, counting how many reference each entity name across the subject, goal, target, result, and capability attributes. For the relationship count, it looks up whether a node for the entity already exists in the graph and counts its edges.

One subtlety: judgment-type memories use compound anchors — `negotiate:success` rather than just `success`. The lookup falls back to checking both halves of the compound when the full key doesn't match.

## What This Changes in Practice

For well-referenced entities with graph presence, the scores are comparable to before. For novel entities appearing for the first time with a single mention, structural evidence starts low — which is correct. A single uncorroborated observation of an entity nobody has mentioned before IS weak evidence, regardless of what confidence label the LLM attached.

The corroboration gate remains the primary filter. An entity below the minimum corroboration count gets a score of zero no matter how strong the structural evidence. And corroboration itself is structural — it counts how many independent memories report the same proposition.

The capacity modulation — Cattell's investment theory scaling, where relational complexity modulates what an agent abstracts from experience — is unchanged. The scorer still takes the evidence × capacity product. Only the evidence input changed.

The `ConfidenceCalibrationPhase` that runs post-graduation, recalibrating node confidence from edge counts and mention diversity, is also unaffected. It operates on nodes already in the graph, not on memories being graduated. The two phases now use similar structural signals at different lifecycle points — pre-graduation and post-graduation — but they're independent.

## The Broader Point

This is a small change in code — a few lines of formula, two new fields on a record, a mention cache, a relationship lookup. But it represents a design stance worth stating explicitly: don't trust LLM self-reports when computable alternatives exist. The LLM's job is to extract entities and relationships from text. Whether those extractions are reliable is a question the graph can answer better than the LLM can.
