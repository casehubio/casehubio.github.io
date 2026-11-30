---
title: "The query knows what it wants"
date: 2026-11-30
entry_type: note
subtype: diary
projects:
  - casehubio/neocortex
series: issue-597-habit-deliberation-dual-process
tags: [caps, habit, dual-process, behavioral-synthesis, cognitive-architecture]
---

Every observation that hits the cognitive pipeline gets the same treatment: full CAPS settling, full regulation cascade, full deliberation. A character who has frozen in terror a hundred times under threat goes through the same 100-iteration attractor computation as a character encountering its first dangerous situation. That's expensive, and it's wrong. Real characters have habits.

The literature on this is clear. Daw, Niv and Dayan (2005) formalised the arbiter as a Bayesian reliability-weighted switch between model-free (cached state→action values) and model-based (forward planning). Wood and Neal (2007) pinned down the mechanism: habits are context→response associations that fire from the situation itself, not from goals. Wood and Rünger (2016) added the diagnostic: habits are insensitive to outcome devaluation — they persist even after the reward changes.

The natural instinct is to build a parallel pathway. A "model-free controller" that caches situation→action mappings and races against the deliberative system. An arbiter that picks the winner based on some uncertainty measure. That's what the issue description sketched, and it's what we started with.

We found something better.

## The reframing

The key insight came from tracing where behavioral output actually originates in the pipeline. Regulation settling at tick time serves regulation strategy selection and situational personality — it must always run when there's a fresh appraisal. But behavioral output doesn't come from tick-time settling. It comes from the BEHAVIORAL subgraph via BehavioralPromptSection — crystallised attractor nodes that BehavioralSynthesisPhase built during consolidation.

The habit/deliberation arbiter is not about skipping settling. It's a prompt-level concern: how automatic should a crystallised response *feel* to the character?

The LLM is the deliberation system. It already receives behavioral tendencies and chooses how to act on them. Telling it "without thinking, you freeze" produces qualitatively different behavior from telling it "you have a noticeable tendency toward freezing." The framing modulates the automaticity, and the LLM's response generation naturally shifts.

This eliminates the three structural problems with the competing-controllers approach. No circularity (you don't need to settle CAPS to decide whether to settle CAPS). No blending problem (you're not trying to merge two incompatible behavioral outputs). No new storage mechanism (the BEHAVIORAL subgraph already has the data).

![Habit reliability data flow — consolidation stores fingerprints, rendering computes reliability and selects framing band](images/2026-11-30-habit-data-flow.svg)

## Situation fingerprints

The existing BEHAVIORAL nodes store a `dominant-input` — the single CAPS input node with the highest activation. That's too coarse. "Physical threat → freeze" and "physical threat with powerlessness → freeze" should be distinguishable from "physical threat with escape routes → flight."

We added a `situation-fingerprint` property: the full CAPS input activation vector, serialised as a sorted pipe-delimited string (`physical_threat:0.80|powerlessness:0.55`). EMA-updated with 0.85 retention on each consolidation pass — higher than the 0.5 used for attractor strength because the context signal needs to stay stable while the response strength evolves.

The per-experience sourcing was important to get right. BehavioralSynthesisPhase classifies each graduated experience individually (concurrent via virtual threads) before merging into a composite for CAPS settling. We retain the individual classifications and use only the ones whose dominant-input matches each BEHAVIORAL node's key. Without this, a batch containing both a threat experience and a rejection experience would average their fingerprints onto every node, destroying the context discrimination that makes habits useful.

## The formula

Habit reliability is four factors, multiplicative:

```
context_match    = cosineSimilarity(current_vector, stored_fingerprint)
experience_depth = min(1.0, source_count / 10)
response_strength = EMA strength
arousal_gate     = 1 − smoothstep((arousal_delta − 0.3) / 0.3)
```

Each maps to a literature construct. Context match is Wood's context stability. Experience depth is MDL-C's compression (Moskovitz et al. 2024). Response strength is Daw's model-free Q-value reliability. The arousal gate is Wood and Neal's finding that elevated arousal breaks habits.

The arousal gate is baseline-relative — `arousal_delta` is current arousal minus the agent's MoodBaseline. An anxious character with baseline arousal of 0.5 needs to reach 0.8 for habits to start suppressing. This matters because anxious people form habits readily — habits reduce decision-making anxiety. An absolute threshold would prevent them from ever reaching the automatic band.

Multiplicative composition means any zero factor kills the reliability: no context match, no habit. No experience, no habit. No strength, no habit. High arousal, no habit. These are correct constraints — a "habit" missing any of these conditions is not a habit.

## What we didn't build

Outcome-sensitive decay. The literature is explicit: habits are defined by their insensitivity to outcome devaluation (Wood and Rünger 2016, §3.2). A rat trained to press a lever for food continues pressing after the food is devalued. If the response changed with the outcome, it would be goal-directed, not habitual. So habits in this system weaken only through natural EMA decay when new experiences in similar contexts produce different outcomes. The character must actually re-experience the situation — just knowing the outcome changed is not enough.

Implementation intentions ("if X, then Y instead of Z") are architecturally compatible but out of scope. They'd be modelled as goal-directed behavioral constraints, not habit-system modifications.

## Where this goes

The feature ships gated by `HabitConfig.enabled` (default false). Fingerprints accumulate during consolidation regardless — they're low-cost properties on existing nodes. Enabling the rendering path is a configuration change, not a code change.

The interesting question is what happens in the longitudinal tests when habits interact with the other subsystems. A character with a strong avoidance habit under threat, whose regulation system has learned to reappraise fear, creates exactly the kind of tension that makes characters feel real: the automatic pull against the deliberate override, visible in the prompt as competing framings. That tension is not a bug to fix — it's the dual-process model working as designed.
