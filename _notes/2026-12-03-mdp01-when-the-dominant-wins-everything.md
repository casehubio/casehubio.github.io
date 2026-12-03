---
layout: post
title: "When the Dominant Wins Everything"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, CAPS, consolidation, behavioural-synthesis, batching]
---

# When the Dominant Wins Everything

Yesterday's fingerprint validation (Experiment 4 in the [previous entry](2026-12-02-mdp01-stress-testing-the-fingerprints.md)) surfaced a problem I hadn't anticipated. The fingerprint logic itself was fine — cosine similarity discriminated contexts correctly, EMA converged, magnitudes scaled. But the step *before* fingerprints — CAPS settling during consolidation — had a winner-take-all failure mode that made the fingerprints irrelevant.

The setup: `BehavioralSynthesisPhase` picks up graduated experience nodes from the COGNITIVE subgraph, classifies each one through the CAPS topology to get activation vectors, then settles the network to find attractor states. Those attractors become behavioural nodes — the crystallised patterns that shape future prompts.

The problem was the max-pooling step. All per-experience activations were merged into a single composite vector before settling. If ten threat experiences activated `physical_threat: 0.8` and ten social experiences activated `social_threat: 0.7`, the composite looked like `{physical_threat: 0.8, social_threat: 0.7, ...}`. The dominant key won the settling pass. Every attractor came out tagged with `physical_threat` as its dominant input.

The numbers from the validation test made it concrete: batched consolidation produced 16 behavioural nodes, all with `physical_threat` dominant. Zero `social_threat` nodes. The same experiences processed sequentially — threat-only days followed by social-only days — produced 24 nodes across both contexts.

## The fix

The issue description (#1277) already had the approach: partition experiences by dominant classification input before settling. Each partition gets its own CAPS settling pass, its own attractor creation, its own displacement decay.

![Before/after: single-pass vs per-partition settling](images/2026-12-03-batching-before-after.svg)

The implementation introduced a `NodeClassification` record to track each graduated node's classification result alongside the node itself. After the virtual-thread classification phase completes, the results are grouped by dominant input into a `TreeMap` (sorted for deterministic world replay — the `WorldSavePointTest` demands byte-identical runs from the same starting state, and `HashMap` iteration order doesn't give that).

Each partition then follows the same settling path the old code used globally: max-pool the partition's activations, merge in agent-level drive and dissonance signals, settle CAPS, create or strengthen attractors. Weight learning contexts are collected across all partitions and applied in a single `updateAndSave` call — this avoids multiple compare-and-set saves while keeping the learning correctly scoped to each partition's episode activations.

The fingerprint computation (`computeFingerprintVector`) already filtered per-experience activations by dominant input, so it needed no changes. The partitioning just moved the filtering earlier — from fingerprint time to settling time.

## What it looks like now

After the fix, the batched pipeline produces 24 behavioural nodes with both `physical_threat` and `social_threat` represented — matching the sequential pipeline exactly. The extreme-batch test (4 contexts, unequal counts: 20/20/20/5 per day) also shows at least 3 distinct dominant inputs where before it showed only 1.

The interesting thing is how small the actual change turned out to be. The `run()` method is roughly the same length. The core loop gained one level of nesting — `for (var partEntry : byDominant.entrySet())` wraps the settling-and-attractor block. Everything else is structural rearrangement.

One existing unit test needed a tweak: `emaUpdatesFingerprintOnExistingAttractorNode` had two activations tied at 0.80, relying on `HashMap` iteration order to break the tie. With partitioning, the tie-breaking determines which partition the experience lands in. I changed the second activation from 0.80 to 0.70 — the test shouldn't depend on iteration order for tied values.

This is the last item on the #597 habit system queue. The batch is ready to land.
