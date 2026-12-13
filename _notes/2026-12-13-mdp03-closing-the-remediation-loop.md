---
layout: post
title: "Closing the Remediation Loop"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [quality, remediation, inspection, llm, consolidation, cognitive-graph]
series: issue-1376-pipeline-progress
---

# Closing the Remediation Loop

The [previous entry](2026-12-13-mdp02-when-the-graph-grades-itself.md) described the design for quality inspection — the idea that every finding should carry an LLM-answerable question. Today we built both sides: the inspection that asks the questions and the remediation that answers them.

## From findings to prompts

`QualityInspectionPhase` runs at `@Priority(50)` in the consolidation pipeline and produces an `InspectionReport` with findings across eight categories. The interesting bit isn't the detection — orphan detection, contradiction detection, gap analysis all existed already in `MindMapAnalyzer` and `InformationGapDetector`. What's new is the packaging. Each finding wraps a specific question and a context map that together form the material for an LLM prompt:

```java
new InspectionFinding(
    FindingCategory.ORPHANED_NODE,
    InspectionSeverity.MEDIUM,
    "Node 'Unknown Person' has no edges",
    List.of("node-1"),
    "Who is Unknown Person? What is their relationship to the subject?",
    Map.of("entityName", "Unknown Person", "subgraphType", "person"));
```

The `question()` is what gets sent to the LLM. The `context()` map gives it enough to reason about — entity name, subgraph type, edge types, confidence values. A downstream consumer doesn't need to know how to construct an LLM prompt from raw graph data; the finding already carries everything it needs.

## The remediation phase

![Inspection to remediation data flow](images/2026-12-13-inspection-remediation-loop.svg)

`QualityRemediationPhase` at `@Priority(51)` takes that report and feeds it through `MindMapExtractor` — the same extraction pipeline that handles knowledge enrichment. Findings are grouped by category so similar questions go in one LLM call. The extractor parses the response into entities and relationships, applies them to the graph with `INFERRED` confidence, and sets provenance to `quality-remediation`.

The key constraint was reusing `MindMapExtractor` rather than building custom LLM interaction. The extractor already handles prompt construction, JSON response parsing, entity resolution against existing nodes, edge creation, and confidence assignment. Building a parallel system for remediation would have meant duplicating roughly 400 lines of extraction logic for marginal flexibility.

The tradeoff: remediation outcomes have to be classified heuristically from the extraction result rather than being part of the LLM response. If the extractor returns entities and relationships that address the finding, it's `RESOLVED`. Empty response means `UNRESOLVABLE`. If the extraction's contradictions list flags the entity, `REMOVAL_RECOMMENDED`. It's coarse, but it's a first iteration — a classification pass can be added later if the heuristic proves too noisy.

## What doesn't get remediated

Two of the eight categories — confidence clustering and structural anomalies — skip the LLM entirely. Clustering is an observation about the confidence distribution, not something an LLM can fix by answering a question. Structural anomalies (sparse k-cores) are graph-topology concerns that need human judgment about whether missing connections represent genuine gaps or simply the limits of the source material. These go straight to the unresolved list, which will feed into the concern file once that's built.

## Delta tracking

The inspection phase stores its finding counts on a sentinel node in the type-system subgraph. On the second run, it reads back the previous counts and computes an `InspectionDelta` — how many orphans were there before, how many now. This is how the pipeline will eventually know whether remediation is making things better or just churning. The sentinel follows the same pattern as `ExperienceConsolidationPhase`'s consolidation-state node — infrastructure disguised as graph data, prefixed with an underscore to mark it as such.

## The cycle starts to close

The pipeline now has four of the five pieces: generate → gestate → inspect → remediate. The missing piece is convergence — feeding unresolved findings and removal recommendations into a persistent concern file for human review, then re-ingesting with the new knowledge. That's the concern management phase, next in the queue.

The more interesting question is what happens when the full cycle runs against Darwin. The inspection will find orphans left over from incomplete extraction. Remediation will ask the LLM to fill in the gaps from its training data — Darwin is well-enough known that most factual questions should get reasonable answers. The delta on the second pass should show the counts dropping. If they don't, either the prompts are wrong or the extraction schema can't express what the LLM is trying to say. Both of those are tractable problems, and the structured findings make them debuggable.
