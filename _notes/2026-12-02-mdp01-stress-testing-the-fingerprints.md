---
layout: post
title: "Stress-Testing the Fingerprints"
date: 2026-12-02
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, habits, CAPS, validation, fingerprints, cosine-similarity]
---

# Stress-Testing the Fingerprints

The habit system stores a "fingerprint" for each behavioural attractor — a serialised CAPS activation vector that captures what the situation looked like when the habit formed. When a new situation arrives, `HabitReliabilityComputer` computes cosine similarity between the current CAPS activations and the stored fingerprint. High similarity means the agent is in familiar territory and the habit fires automatically. Low similarity means context has changed and the habit weakens.

The spec review for #597 flagged four empirical limitations (§9.4) that needed validation before this goes to production. I'd been putting it off because the experiments needed the longitudinal test harness (#1263) to be in place first. It is now, so today was the day.

## The sparsity question

The first worry: most situations only activate 3–5 of the 40 CAPS input nodes. Cosine similarity on sparse vectors is dominated by the largest term. If the dominant activation (`physical_threat=0.8`) overwhelms the secondaries (`powerlessness=0.4`, `social_threat=0.3`), then every threat situation would look identical to the fingerprint — no discrimination.

I built activation vectors by hand, sharing the same dominant but with completely different secondary patterns, and measured the cosine similarity between all pairs.

![Cosine similarity across different secondary patterns](images/2026-12-02-fingerprint-sparsity.svg)

The results landed in the useful zone. Same dominant with different secondaries: 0.72. Add a third secondary and it drops to 0.64. The dominant term does contribute heavily — a bare dominant-only vector has 0.85 similarity to any variant — but the secondaries move the needle enough that the `pullBand=0.3` threshold in `HabitConfig` produces meaningful discrimination.

The magnitude test was also reassuring: a secondary at 0.15 barely registers (0.88 similarity to a base with a different secondary), but at 0.7 the similarity drops to 0.67. The signal scales with activation strength. This is exactly what you want — weak activations shouldn't dominate context matching, but strong ones should.

## EMA convergence

Second worry: an LLM classifier will produce slightly different activation vectors for the same situation described in different words. The fingerprint uses EMA averaging (retention 0.85) to smooth this noise, but does it converge fast enough?

I simulated noisy classifications by perturbing the true activation vector by ±15% per dimension, then ran 20 EMA updates. Convergence was near-instant — the fingerprint hit 0.9999 similarity to the true vector by pass 5. Even a single wildly different outlier (a completely wrong classification injected into a stable fingerprint) caused only a 2.4% drop, and one correct observation recovered most of it.

The ±15% noise model is generous — it preserves relative proportions, so the direction barely changes. Real LLM classification noise that adds or removes activated dimensions would be harder. But with `CbrCachingSituationDecorator` caching identical descriptions and the EMA smoothing what gets through, this combination handles realistic variation comfortably.

## The granularity wall

Third worry: "A stranger mocked you in front of everyone" and "Your best friend mocked you in front of everyone" — do they produce different fingerprints?

They don't. The keyword classifier maps both to `{social_threat: 0.7}` because the discriminating keyword is "mocked", present in both. The relationship words ("stranger", "best friend") aren't in any input node's vocabulary. I ran two full pipelines, each trained on one variant for 10 days, and the fingerprints came out identical: `social_threat:0.70` on both sides, cosine similarity 1.0.

This is the expected limitation of keyword classification. The `LlmSituationClassifier` would likely differentiate these — it understands that a friend's mockery activates `betrayal` while a stranger's does not. And the topology already has the right input nodes for it: `perceived_responsiveness`, `power_asymmetry`, `social_isolation` could all carry the social context signal. The keyword classifier can't reach them because the discriminating words aren't in its vocabulary. For production use with an LLM classifier, this limitation may not manifest. For the scripted test harness, it's a known constraint.

## The batch effect

Fourth worry, and the one that turned out to matter.

`BehavioralSynthesisPhase` processes all graduated experience nodes in a single consolidation pass. It classifies each one independently — threat experiences get `physical_threat` activations, social experiences get `social_threat`. But then it max-pools the per-experience activations into a single composite vector and settles CAPS once on that composite. Every attractor from that settling carries the composite's dominant input.

When I ran 10 days of mixed threat + social experiences with daily consolidation, the batched pipeline produced 16 behavioural nodes — all with `physical_threat` as the dominant input. Zero `social_threat` attractors. The keyword confidence for "attacked" (0.9) is higher than "mocked" (0.7), so `physical_threat` wins the max-pool every time.

![Batched vs sequential consolidation](images/2026-12-02-batch-effect.svg)

The sequential pipeline — same experiences, but threat-only days followed by social-only days — produced 24 nodes across both dominant inputs: 9 `physical_threat` and 15 `social_threat`. Separating the contexts let each one be the dominant input in its own consolidation pass.

This isn't subtle. Mixed-context consolidation suppresses every context except the strongest. The per-experience classification is correct — the fingerprints use per-experience activations, not the composite. But attractor creation depends on the composite settling, and the composite has one dominant.

## What to do about it

The fix is classification-aware batching: `BehavioralSynthesisPhase` should partition graduated experiences by their dominant classification input before settling CAPS, running separate settling passes for each partition. This preserves context diversity without changing the consolidation schedule. The per-experience fingerprint logic already works correctly — it filters by dominant input. Only the settling step needs partitioning.

I haven't implemented it yet — that's a separate issue. The finding is documented in the validation report, and the test (`S17HabitFingerprintValidationTest`) quantifies the problem clearly enough that the fix can be verified against the same measurements.
