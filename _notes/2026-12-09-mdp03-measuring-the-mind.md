---
layout: post
title: "Measuring the Mind"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [inception, quality-scoring, connectome, richness, cross-subject]
series: issue-1338-inception-pipeline
---

# Measuring the Mind

*Continues from [The Quality Mirror](2026-12-09-mdp02-the-quality-mirror.md).*

The inception pipeline can now produce a connectome from an engram and
review it with an LLM. What it couldn't do was give me a number — a
fast, mechanical read on whether the formed brain state is rich enough,
without waiting for an LLM to reason about it.

The Python `dimensional_richness.py` does this for raw engrams. It scores
15 cognitive dimensions — affect, OCC emotions, SEC appraisal, action
tendencies, drive impact, CAPS inputs, goals, relationships, distortions,
moral reasoning, defense mechanisms, theory of mind, cultural context,
sub-thoughts, habituation — and grades each as RICH, ADEQUATE, or THIN.
I've been running it after every extraction pass to see what improved and
what regressed.

But the Python scorer reads flat JSON. After inception, the data lives in
three Java stores: MindMapStore (graph nodes and edges), CaseMemoryStore
(memories with cognitive attributes), and CapsEngine (personality weights).
The consolidation phases that run during inception — experience graduation,
behavioural synthesis, goal resolution — transform the engram's raw data
into higher-level cognitive structure. The scorer needed to see the formed
state, not the raw input.

## ConnectomeScorer

The Java scorer mirrors the Python scorer's 15 dimensions with matching
thresholds, adapted to query stores instead of parsing JSON. Each
dimension is a `ConnectomeDimension` — a functional interface with one
method: `DimensionScore score(StoreContext ctx)`. The composition root,
`ConnectomeScorer`, wires all 15 and returns a `ConnectomeReport`.

I added a fourth grade: NONE. The Python scorer conflated "literally zero
data" with "sparse data" — both became THIN. That distinction matters. A
dimension graded THIN tells you to improve extraction. A dimension graded
NONE tells you the extraction pipeline isn't producing this data at all.
Different problems, different fixes.

![Three quality layers for inception connectomes](images/inception-quality-layers.svg)

The three layers now form a progression: `dimensional_richness.py` checks
the raw engram before import, `ConnectomeScorer` checks the formed stores
after inception, and `InceptionReviewPipeline` runs the LLM-driven
adversarial review. The first two are fast and cheap — the LLM review is
the expensive one. Running the mechanical scorers first means the LLM
review only sees connectomes that already pass the population completeness
bar.

## The Comparison Matrix

The real payoff is the cross-subject comparison. `ConnectomeComparison`
runs all 14 biographies through inception and scoring, producing a matrix
that shows every dimension for every subject at a glance:

```
                       Affect  OCC  SEC  Action Drive CAPS Goals  Rel Distort Moral Defense  ToM Cultural SubTh Habit
Atticus Finch            RICH RICH RICH   RICH  RICH RICH   ADQ RICH    RICH  RICH    RICH NONE    RICH  RICH  RICH
Ban Zhao                 RICH RICH RICH   RICH  RICH RICH   ADQ RICH    RICH  RICH    RICH  ADQ    RICH  RICH  RICH
Darwin                   RICH RICH RICH   RICH  RICH RICH   ADQ RICH    RICH  RICH    RICH THIN    RICH  RICH  RICH
...
```

Two findings surfaced immediately. Theory of mind is the weakest dimension
corpus-wide — four subjects grade NONE, six grade THIN, one ADEQUATE. The
extraction pipeline isn't producing structured ToM annotations at a rate
that meets the scorer's thresholds. The goal system is consistently
ADEQUATE across all subjects, sitting below the RICH threshold (15 goals
with 50% memory coverage and 2+ statuses). Both are actionable targets
for the next extraction improvement pass.

Three subjects (Confucius, Frida Kahlo, Napoleon) fail inception entirely
due to goal urgency values stored as text ("persistent", "high") instead
of numbers. That's a pre-existing engram data issue, not a scorer bug —
the comparison isolates the failure and continues with the remaining 11.

## Closing the Loop

This wraps up the inception pipeline epic (#1338). The full chain now runs:
engram extraction → richness scoring → inception → mechanical quality
scoring → LLM quality review → connectome snapshot. Each stage has its own
quality gate. The mechanical gates are fast and deterministic; the LLM
gate is deeper but expensive.

A follow-up issue (#1345) will add the NONE grade to the Python scorer for
parity — a small change, but it means both scorers produce identical grades
for the same data, regardless of which stage you run them at.
