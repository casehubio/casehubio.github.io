---
layout: post
title: "Measuring What Matters"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognitive-extraction, pipeline-quality, richness-scorer, trajectory-synthesis]
series: issue-577-napoleon-corpus-import
---

# Measuring What Matters

Continued from [The Engram Knows What It Doesn't Have](2026-12-06-mdp02-the-engram-knows-what-it-doesnt-have.md).

The last session diagnosed the problem: four cognitive richness dimensions had no structured extraction fields, three extracted dimensions were silently dropped by the assembly whitelist, and habituation had zero cross-memory trajectories. This session built the tools.

## The richness scorer

The spec prescribes fifteen cognitive richness dimensions. The old pipeline checked whether a field was populated — PAD present? Check. OCC emotions present? Check. This tells you nothing about whether the content is meaningful. Habituation was "populated" on 70% of memories, all of them hollow point estimates.

I built `dimensional_richness.py` with per-dimension heuristics that ask harder questions. PAD isn't just present/absent — it checks whether values are non-trivial (at least one axis above 0.1). OCC emotions need ten or more distinct types across half the memories to score RICH. Habituation needs at least three "habituated" memories plus a mix of novel/familiar/habituated to show an actual trajectory.

The first run across all five engrams:

```
            Affect  OCC  SEC Action Drive  CAPS Goals   Rel Distort Moral Defense   ToM Cultural Sub-thought Habit
Atticus       RICH RICH RICH   RICH  RICH  RICH  RICH  RICH    RICH  RICH    RICH  RICH     RICH        RICH   ADQ
Darwin        RICH RICH RICH   RICH  RICH  RICH  RICH   ADQ    RICH  RICH     ADQ  THIN     RICH        RICH  RICH
Frida         RICH RICH RICH   RICH  RICH  RICH  RICH  RICH    RICH  RICH    THIN  RICH     RICH        RICH  RICH
Marcus        RICH RICH RICH   RICH  RICH  RICH  RICH  RICH    RICH  RICH     ADQ  RICH     RICH        RICH  RICH
Napoleon      RICH RICH RICH   RICH  RICH  RICH  RICH   ADQ    RICH  RICH    RICH  THIN     RICH        RICH   ADQ
```

The interesting thing isn't the RICH cells — it's where the scorer disagrees with the manual assessment from the authoring spec. The spec had habituation THIN across all five. The scorer gives Frida, Darwin, and Marcus RICH because they have enough habituated/familiar/novel variety in the data. The difference is that the spec was asking "are there real habituation trajectories?" (no) while the scorer is asking "is the per-memory habituation field well-populated?" (yes). Both are right. The scorer catches surface richness; the trajectory synthesis step (below) will catch depth.

## Four new extraction fields

Defense mechanisms, moral reasoning, theory of mind, and cultural context had no structured output from the enrichment LLM. I added four sections to the enrichment prompt:

| Field | Structure | What it captures |
|-------|-----------|-----------------|
| `defense_mechanisms` | type, strength, trigger, protected_from | Sublimation, denial, projection — with what triggered it and what it shields |
| `moral_reasoning` | foundation (Haidt), direction, strength, reasoning | Which moral foundation, whether upheld or violated, and the logic |
| `theory_of_mind` | target, attribution, accuracy, confidence | What the subject thinks someone else thinks — and whether they're right |
| `cultural_context` | norm_type, description, subject_stance | The cultural force at play and whether the subject conforms, resists, or is conflicted |

The enrichment prompt already runs eighteen extraction sections per memory. Four more is marginal cost — the LLM reads the same passage regardless. The assembly whitelist now carries all four through to the engram, alongside the three fields (belief_extraction, expectation_violation, belief_entrenchment) that were being silently dropped.

The richness scorer was updated to prefer these structured fields when they exist, falling back to keyword detection for existing engrams that haven't been re-extracted yet. Same scores on the current corpora — the keyword fallback preserves backward compatibility.

## Trajectory synthesis

The pipeline's architectural gap was between enrichment and assembly. Per-memory enrichment produces point estimates. Assembly consolidates them. Nothing connected related memories across time.

`synthesize_trajectories.py` slots between the two. It runs five synthesis operations:

1. **Habituation** — groups memories by shared entity, orders by temporal period, derives whether the response habituated, sensitised, or fluctuated
2. **Defense patterns** — groups by mechanism type across the life, tracks recurring triggers
3. **Belief evolution** — connects belief_extraction to belief_entrenchment instances, tracks reinforcement and revision
4. **Relationship trajectories** — groups by other_agent, derives trust/quality arc
5. **Theory of mind development** — tracks attribution accuracy about specific people over time

![Pipeline before and after](images/2026-12-06-pipeline-before-after.svg)

The first run on existing engrams found 28–57 trajectories per corpus. All from habituation and relationship data — the other three operations produce nothing yet because the new extraction fields haven't been run. The Frida corpus shows 15 habituation trajectories (entities like "Mexico City" with 9 data points spanning 1907–1954) and 13 relationship trajectories (Diego with the most interactions, as expected).

## What's next

The pipeline can now extract, synthesise, and score all fifteen cognitive richness dimensions. What it hasn't done yet is re-extract. The existing engrams were built with the 18-field prompt. The re-run with 22 fields will populate defense mechanisms, moral reasoning, theory of mind, and cultural context — and the trajectory synthesis will connect them across time.

The methodology audit (#1296) is next. Then the authoring improvements and validation before the full re-run. The scorer gives us a baseline to compare against.
