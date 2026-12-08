---
layout: post
title: "The Direction That Dissolved"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, belief-revision, pid-5, entrenchment]
---

# The Direction That Dissolved

The original issue asked for four things: revision history, asymmetric resistance, personality-mediated resistance, and directional entrenchment. The last one sounded like the hard part. A character betrayed three times should resist trusting again — but what does "direction" mean for a free-text belief? How do you computationally distinguish "trust → distrust" from "distrust → trust" when beliefs are prose, not structured values on an axis?

The answer, it turned out, was that the question was wrong.

## Two Mechanisms, Not Four

When I sat with the first-principles analysis, "direction" dissolved into two simpler things that were already implicit in the system.

**Revision fatigue.** A belief that's been revised many times is costly to revise again, regardless of direction. The cognitive system has learned this is contested ground. If you've changed your mind about Alice five times, the sixth change is expensive whether it's toward trust or distrust. This is captured by a single counter — revision count — inherited across the supersession chain.

**Pattern confirmation.** When the same lesson is learned repeatedly (trust → betrayal, trust → betrayal), it's not that "distrust" is entrenched as a direction. It's that each confirming cycle reinforces the current belief while simultaneously incrementing the revision count. The existing reinforcement mechanism already handles strengthening. What was missing was that reinforcement from a repeated pattern should be stronger than reinforcement from novel evidence.

The "direction" concept is an emergent property of these two, not a separate tracked dimension. A character betrayed three times has revision count 6 (three full cycles), making revision expensive. Their current "distrust" belief has been reinforced by three confirming episodes, making it strongly held. Both effects resist the same thing — revising back to trust — without anyone having to define what "direction" means.

## The Formula

The decay formula went from flat to hyperbolic:

```
effectiveDecay = baseDecay × contradictionStrength / (1 + revisionCount × resistanceFactor)
```

![Decay resistance over revision cycles](images/belief-entrenchment-formula.svg)

At revision count zero, the formula degenerates to the original — every existing test passes unchanged. At count 5 with a neutral resistance factor (0.3), decay drops to 40% of base. A rigid character with factor 0.6 hits 25%. A flexible one at 0.1 stays at 67%. The formula never reaches zero — strong enough evidence can always revise a belief.

Reinforcement mirrors this:

```
scaledStep = reinforcementStep × (1 + revisionCount × reinforcementScale)
```

Pattern-confirmed beliefs harden faster through ordinary evidence. At count 5 with scale 0.1, reinforcement is 50% stronger than base. Modest, testable, composable with the resistance on the other side.

## Personality Mediation

The resistance factor is derived from three PID-5 facets in `CognitiveDerivationEngine`, following the same `term()` pattern as every other personality-mediated parameter:

| Facet | Coefficient | Why |
|-------|-------------|-----|
| Rigid Perfectionism | +0.4 | General cognitive inflexibility — the strongest driver |
| Perseveration | +0.3 | Inability to shift from established patterns |
| Suspiciousness | +0.2 | Resistance to externally-sourced contradiction |

Baseline 0.3, clamped to [0.1, 0.6]. The coefficients and clamp range are design choices. A character with no PID-5 facets gets the neutral baseline. A maximally rigid character entrenches fast. A maximally flexible one still entrenches — just slower.

## What Schemas Revealed

Schemas showed up as a gap during review. The spec said "same mechanism applies to schemas," but schemas don't work like beliefs. Beliefs decay on contradiction — confidence drops, and if it falls below the supersession threshold, the belief is replaced. Schemas skip the decay entirely: once they accumulate enough independent contradictions (three by default), they supersede outright.

The resistance formula divides the decay. No decay, nothing to divide. The revision-count inheritance is still correct — it's forward-looking state for when schema entrenchment gets its own mechanism. But the formula can't apply identically. This is the kind of thing that only surfaces when you try to implement a spec that generalised too early.

## The State Is One Property

The entire mechanism adds one node property: `revision-count`. A string holding an integer, inherited +1 on supersession, defaulting to 0 when absent. No new tables, no new SPIs, no new stores. The supersession chain already provides the full revision history; the count is a denormalised summary for formula efficiency.

The `NumberFormatException` guard on reading the property is the kind of thing that matters in production: a corrupted string would have caused permanent livelock, with the phase failing every consolidation tick and the cursor never advancing. The existing `evidenceTime` method in the same file had exactly this pattern for `DateTimeParseException`. Following it was a one-line fix, but the reviewer was right to flag it.i
