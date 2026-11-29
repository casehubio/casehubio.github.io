---
layout: post
title: "Rewarding Diverse Evidence"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [trust, anti-gaming, diversity, selection, attestation-relevance]
series: issue-267-anti-gaming-observability
---

# Rewarding Diverse Evidence

The [previous entry](2026-11-27-mdp01-making-anti-gaming-visible.md) made the anti-gaming countermeasures visible — operators can now see how often the independence cap fires and what the evidence diversity distribution looks like. This session adds the positive counterpart: a small selection-time bonus for agents whose trust scores are backed by structurally diverse attestor groups.

The independence cap (#257) is a negative signal — it penalizes homogeneous evidence by downweighting same-unit attestations when they exceed 60% of the pool. That's the right tool for preventing concentrated evidence from inflating scores. But it doesn't distinguish "this agent happens to have only same-unit attestors" from "this agent has attestors spanning five different organisational units at multiple hierarchy levels." Both get the same treatment: no penalty. The diversity bonus closes that gap.

## Why Not a Relevance Factor?

The obvious implementation would be another `AttestationRelevanceFactor` — a weight > 1.0 for cross-unit attestations, boosting diverse evidence. That doesn't work. The ledger's `TrustScoreComputer` applies mass-preserving normalization after relevance composition: it redistributes evidence mass so the total is preserved, preventing topology from shrinking or inflating the Beta prior. A factor that uniformly boosts all attestations in a diverse pool is a no-op after normalization. The total mass stays the same.

This was the first design decision and it eliminated an entire category of approaches. The bonus can't live in the trust computation pipeline at all. It has to operate later — at selection time, where `SimpleAgentSelector` ranks candidates by trust score.

## The Graduated Formula

A flat DIVERSE/HOMOGENEOUS binary was too coarse. The issue explicitly raised "shallow diversity" — ten attestors from two sibling units at distance 2 is not the same quality of evidence as ten attestors from five units spanning distances 1 through 4. I wanted two dimensions: breadth (how many distinct observation contexts) and depth (how structurally independent those contexts are).

The formula:

```
bonus = baseDelta × min(distinctUnits / targetUnits, 1.0) × min(meanOrgDistance / maxObservedDistance, 1.0)
```

`baseDelta` is the maximum bonus (0.03 by default — intentionally small). `targetUnits` defines "fully diverse" (default 4). `maxObservedDistance` is computed tenancy-wide from observed attestation data, not configured.

That last choice matters. I initially had a configured `maxExpectedDistance` defaulting to 4, matching the proximity factor's weight table. The decision review caught the problem: a flat startup with max org depth 2 would need a different config than a multinational with depth 6. Computing from observed data eliminates the knob and self-adapts to org structure. It also means early-lifecycle tenancies with limited data get conservative bonuses that naturally differentiate as more attestations arrive.

![Diversity bonus pipeline — from snapshot enrichment through assessment to selection-time ranking](images/diversity-bonus-pipeline.svg)

## Distinct Units Need Identity, Not Distance

Here's where I had to look more carefully at what data was available. The `CrossUnitEvidenceAssessor` already counted same-unit vs cross-unit attestations, but that's a binary partition based on org-distance (1 = same, >1 = different). It couldn't tell you how many *distinct* units were represented. Five cross-unit attestations could come from one sibling unit or five different units — both are "cross-unit count = 5."

To count distinct units, the assessor needs to know *which* unit each attestor belongs to. Org-distance alone doesn't carry that information. The fix: `OrgDistanceAttestationEnricher` now also writes `attestor-unit-ids` — the org units the attestor belongs to — into the attestation's relevance snapshot. The assessor collects these into a set and counts the distinct values.

Historical attestations without the new key get `distinctUnitCount = 0`, which zeros out the bonus. The feature activates gradually as new attestations flow through the enriched pipeline. This is the right convergence behaviour — no retroactive score changes, no migration.

## A New SPI, Not an Extended Collector

The design review's most significant contribution was rejecting my original plan to add `latestDiversityAssessment()` to `TrustObservabilityCollector`. Claude's review pointed out that the collector is an observability concern — counters, rates, dashboard data. Using it as a data source for selection conflates two responsibilities. The alternative: a dedicated `DiversityAssessmentSource` SPI, following the same CDI ladder as every other eidos SPI.

The separation is clean. The assessor records a `DiversitySignal` to the collector (for dashboards) and the caller writes the assessment to `DiversityAssessmentSource` (for selection). Two parallel paths, same data, different consumers.

The caller — wherever `CrossUnitEvidenceAssessor.assess()` runs in the trust computation pipeline — takes the returned assessment and writes it to the source. The assessor stays close to a pure function. The source stores the latest assessment per (tenancyId, agentId) and tracks the running tenancy-wide `maxObservedDistance` from each assessment's `maxOrgDistance`.

## What Changes for Selection

`SimpleAgentSelector` now injects `Instance<DiversityAssessmentSource>` alongside the existing `Instance<TrustScoreSource>`. After scoring each candidate, it queries the latest diversity assessment and computes the bonus. Ranking uses `trustScore + diversityBonus`; the original trust score is preserved on `AgentSelection.Selected` as a separate field.

A concrete example: agent A has trust score 0.72 with homogeneous evidence (single unit). Agent B has 0.70 with diverse evidence (4 units, mean distance 3.0, max observed 4). Agent B's bonus: `0.03 × (4/4) × (3.0/4.0) = 0.0225`. Ranking score: 0.7225 vs 0.72. Agent B wins — by a margin small enough that it's a tiebreaker-strength signal, not a dominant one.

The `EngineAwareAgentSelector` (when it exists) passes `diversityBonus = 0.0` — engine routing strategies incorporate diversity through their own mechanisms if they choose to.

## What's Next

Two tracking issues filed: #282 for actor type variety (human/agent/service as a diversity dimension — deferred because it needs a new enricher) and #283 for wiring `CrossUnitEvidenceAssessor` into the trust computation pipeline (the caller that populates `DiversityAssessmentSource`). The bonus infrastructure is in place; it activates when the pipeline wiring lands.
