---
layout: post
title: "Testing Where the Words and the Feelings Diverge"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, testing, habits, implementation-intentions, arousal, longitudinal]
series: issue-1275-longitudinal-impl-intentions
---

# Testing Where the Words and the Feelings Diverge

Continues from [When the Pull Meets the Plan](2026-12-01-mdp03-when-the-pull-meets-the-plan.md).

Yesterday we built implementation intentions — goal-directed overrides that let a character pre-commit to replacing a habitual response. The unit tests in `BehavioralPromptSectionTest` validated the rendering logic with mocked classification accessors and arousal contexts. What they didn't cover is whether the override actually fires through the full pipeline: consolidation producing the behavioral nodes, a tick producing the CAPS input activations, the appraisal computing mood arousal, and the section rendering the override framing.

The issue called for three scenarios: intention override trajectory (does it work?), goal completion removes override (does it stop?), and arousal suppression (does high arousal kill both habit and intention?). Straightforward enough.

The first surprise was that the BehavioralPromptSection is lint-wrapped in the full pipeline — `promptSections()` applies a lint gate that wraps each section in a delegate, so `instanceof BehavioralPromptSection` returns false. The fix was switching to `renderSections()` with string-based class name matching, the same pattern S15 uses.

## The Arousal Gate

The second surprise was more interesting. I trained the habit on 200 OVERWHELM experiences ("You are attacked by a man with a weapon"), ran 10 days of consolidation, and expected the behavioral nodes to render via the habit path when I triggered with the same OVERWHELM observation. They didn't. Every node rendered through the tendency path instead — "You have a noticeable attentional_deployment-physical_threat" rather than "You feel a familiar pull toward attentional deployment."

The habit path requires `freshInputActivations` to return the CAPS input vector from the current tick's situation classification. Claude traced the issue: the OVERWHELM observation produces an arousal delta of 0.57 above baseline, which drives the arousal gate in `HabitReliabilityComputer` to ~0.028. The gate formula:

```
arousalGate = 1.0 - smoothstep((delta - arousalOnset) / arousalWidth)
```

With `arousalOnset=0.3` and `arousalWidth=0.3`, a delta of 0.57 sits past the onset and deep into the width — the smoothstep kills the multiplier. Every node's reliability drops below `pullBand`, so the habit path produces nothing and all nodes fall through to the tendency path.

This is correct behaviour. The arousal gate exists precisely because high arousal disrupts automatic processing — you don't freeze *automatically* when your heart is pounding and adrenaline is flooding your system. The habit system says "this is so intense that automatic responses break down." That's the right answer for the OVERWHELM scenario.

But it means the OVERWHELM observation can't be the trigger for testing intention overrides. The habit needs to fire for the intention to override it.

## Two Pathways, One Text

The fix revealed something worth naming. A single observation text serves two completely independent functions in the pipeline:

![Dual pathway: words flow through the classifier, emotions through the appraisal](images/2026-12-01-dual-pathway-stimulus.svg)

The **keyword classifier** reads the observation text and matches vocabulary entries — "weapon" maps to `physical_threat` at confidence 0.8. It doesn't care about emotional intensity. The **LLM appraisal** reads the same text and produces SEC dimensions — relevance, conduciveness, urgency — which drive emotions, which shift mood, which feed the arousal gate.

The OVERWHELM stimulus couples these pathways: the words say "attacked with a weapon" (physical_threat classification) and the appraisal says "this is terrifying" (high arousal). For habit formation through consolidation, you want them coupled — the CAPS input activations from the classifier tell `BehavioralSynthesisPhase` which output nodes to strengthen. But for testing the intention override, you need them decoupled: the classifier must still see `physical_threat` (to match the trained habit's `dominant-input`), while the appraisal must produce low arousal (to let the habit path fire).

The solution was a custom `calm_threat` scripted situation:

```java
p.model.situation(CALM_THREAT, new ScriptedModel.Dims(
        0.40, -0.10, 0.70, 0.10, 0.10, 0.90, 0.90, 0.00, 0.50));
```

Moderate relevance, slightly negative conduciveness, high controllability, low urgency. The observation text: "Someone mentioned a weapon nearby" — the keyword "weapon" gives the classifier its `physical_threat` match, but the SEC dimensions produce a mild response that doesn't spike arousal. The habit path fires, the intention check runs, the override renders.

## What the Tests Actually Verify

Five tests, ordered, sharing pipeline state:

1. **Habit without intention.** Consolidate 400 experiences, trigger with `calm_threat`. The habit path fires and renders pull-toward framing. No override text appears. This is the baseline.

2. **Intention override.** Create GOAL nodes with `intention-suppress` targeting every behavioral `caps-node-id` with `dominant-input=physical_threat`. Trigger. The rendering shows "stay calm and assess the situation" — the override framing replaces the automatic framing for every matched node.

3. **Goal completion.** Mark all goals as completed. Trigger. The habit renders normally — no override text. The intention system respects goal lifecycle.

4. **Arousal suppression.** Reactivate the goals, spike arousal via direct mood shift + OVERWHELM trigger. If the section renders at all, it contains no habit framing and no intention framing — the arousal gate suppresses both.

5. **Graph-derived intention.** Abandon explicit goals, create a new goal with `blocks` edges to all behavioral nodes. Trigger with `calm_threat`. The goal node's name ("respond with measured composure") appears as the override text — the graph-derived path infers intention properties from the topology.

The key to stability: targeting ALL behavioral nodes with matching `dominant-input`, not picking one arbitrarily. The CAPS topology produces multiple output nodes from the same input (attentional_deployment, avoidance, flight, freeze, etc.), and nondeterministic map ordering meant `findFirst()` returned different nodes across runs. Creating intention properties for each one eliminated the flake.

The pullBand threshold is 0.15 (lower than the production default of 0.3) and consolidation runs 20 days instead of 10, because the low-arousal `calm_threat` trigger produces lower reliability scores than the high-activation OVERWHELM. The habit needs more consolidation depth to reach the threshold without the arousal gate helping.

What emerges is that testing a cognitive pipeline end-to-end isn't just about wiring — it's about understanding which pathways through the system interact and designing stimuli that separate them when you need to test one pathway without the other interfering.
