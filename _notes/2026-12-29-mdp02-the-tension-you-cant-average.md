---
layout: post
title: "The Tension You Can't Average"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, graph-model, ambivalence, pad, evaluative-space-model]
---

# The Tension You Can't Average

Darwin wanted to publish. He also didn't want to publish. Not at different times — at the same time, about the same thing. Scientific ambition pulling one way, fear of backlash pulling the other. That's ambivalence, and until today the graph couldn't hold it.

The MindMap model gives every node a single PAD triple — pleasure, arousal, dominance. One emotional evaluation per entity. Darwin's publishing node gets one point in affective space. If he's excited and terrified simultaneously, you have two options, both wrong: average the feelings into a tepid middle (losing the tension), or split into two nodes (losing the connection to the same referent). The tension vanishes either way.

## Why the Evaluative Space Model Matters

The key insight comes from Cacioppo and Berntson (1994): approach and avoidance aren't opposite ends of one scale. They're independent dimensions. You can be high-approach AND high-avoidance toward the same object. That independence is the structural fact the graph model was missing.

The fix is evaluative stance nodes. Each stance is a standard MindMapNode with traits (`evaluative-stance` + `approach` or `avoidance`), its own PAD values, and an `evaluates` edge pointing back to the subject entity. No interface changes to MindMapNode. No migration. The ambivalence lives in the graph structure — it emerges from two stance nodes evaluating the same subject from opposing directions.

![Before and after: how the graph represents ambivalence](images/ambivalence-before-after.svg)

## Griffin's Formula Makes It Computable

Ambivalence strength isn't a flag — it's a continuous measure. Griffin's formula:

```
ambivalence = (approach + avoidance) / 2 - |approach - avoidance|
```

where each intensity is the magnitude of the stance's PAD vector. The result is maximal when both poles are strong and balanced, zero when only one pole exists, and negative when one dominates. Darwin's publishing ambivalence scores 0.70 — approach intensity 1.18 (high pleasure, high arousal, moderate dominance) against avoidance intensity 0.86 (negative pleasure, high arousal, negative dominance). That's a strong unresolved conflict, and the formula captures it.

## Two Types of Internal Conflict

The cognitive pipeline already had dissonance detection — finding contradictions *between* different beliefs. "I believe slavery is abhorrent" contradicting a loyalty attractor toward FitzRoy. That's inter-node tension, discovered by an LLM scanning belief-attractor pairs.

Ambivalence is different. It's competing evaluations of the *same* entity — not a contradiction between two separate beliefs, but approach and avoidance pulling simultaneously on a single concept. Different phenomenon, different detection algorithm (mechanical PAD analysis, no LLM), different rendering in the prompt.

![Comparison of dissonance and ambivalence](images/ambivalence-dissonance-comparison.svg)

Both feed into the same downstream plumbing. `TensionSnapshot` already carries two elements with text and strength — the approach and avoidance stances fit that shape exactly. The existing mood-effect pipeline (`DissonanceTickParticipant`) handles ambivalence-sourced tensions without modification. Same discomfort, same arousal boost, different source.

## The Pipeline: BioML to Prompt

Authoring ambivalence starts in BioML. The `@tension` block gains structured `approach` and `avoidance` sub-blocks:

```
@tension publishing-ambivalence
  subject: publishing
  approach
    description: Scientific ambition and desire to establish truth
    pad: 0.7, 0.8, 0.5
  avoidance
    description: Fear of religious backlash and upsetting Emma
    pad: -0.3, 0.6, -0.2
```

Old-format `@tension` blocks with just a description continue to parse as thematic dimensions — backward compatible, no migration needed.

`BiomlCompiler` converts these into stance nodes with `evaluates` edges in the cognitive subgraph. `AmbivalenceDetectionPhase` finds the stance pairs and produces `TensionSnapshot`s. `AmbivalencePromptSection` renders them:

> *You feel torn about publishing:*
> *- Part of you is driven by scientific ambition — this pulls you toward it.*
> *- Another part of you fears the religious backlash — this pushes you away.*
> *This conflict is deep and unresolved, colouring how you think about publishing.*

![Pipeline flow from BioML through to prompt rendering](images/ambivalence-pipeline-flow.svg)

## The Darwin Verification

The issue named three cases. Each maps to a different mechanism:

| Case | Mechanism |
|------|-----------|
| Publishing ambivalence | Stance nodes — approach (ambition) vs avoidance (dread) |
| Emma religious conflict | Stance nodes — approach (love) vs avoidance (religious pain) |
| Slavery/FitzRoy | Existing dissonance — belief vs relationship loyalty |

The third case was never ambivalence. Darwin wasn't torn about slavery — he was firmly against it. The tension was between his moral conviction and his friendship with FitzRoy. That's exactly what `DissonanceDetectionPhase` already handles. The two subsystems complement each other: dissonance for contradictions between beliefs, ambivalence for competing evaluations of the same entity.

## What's Still Ahead

The initial detection phase finds *authored* stance pairs — ambivalence the extraction pipeline identifies from biographical material. Full emergent detection, where the consolidation pipeline discovers ambivalence from conflicting affect signals across accumulated memories, needs cross-subgraph scanning that the current MindMapStore API doesn't make easy. That's a follow-up, not a gap — the structural representation is in place, and the detection algorithm is mechanical once the data is accessible.

There's also the question of how ambivalence resolves. Right now a stance node is static once created. In reality, Darwin's publishing ambivalence resolved — he published. The avoidance stance should decay or be superseded when the approach prevails. That's a consolidation lifecycle concern, and the decay machinery from the dissonance subsystem provides the pattern.
