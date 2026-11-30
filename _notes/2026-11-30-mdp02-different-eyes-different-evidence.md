---
layout: post
title: "Different Eyes, Different Evidence"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [trust, diversity, actor-type, anti-gaming, epistemic-independence]
series: issue-282-actor-type-diversity
---

# Different Eyes, Different Evidence

The diversity bonus from [the previous session](2026-11-29-mdp01-rewarding-diverse-evidence.md) rewards agents whose trust scores come from structurally diverse attestor groups — different org units, greater org distance. But structural diversity misses something: a human reviewer and an AI agent in the same unit provide more independent evidence than ten AI agents scattered across five units. The failure modes are uncorrelated in a way that org structure alone can't capture.

This session adds actor type variety as a second diversity dimension.

## The Epistemic Argument

A September 2026 paper — "Epistemic Sybil Resistance" (Bara, arXiv 2609.01873) — formalises the core insight: another agent is not another observation. An epistemic Sybil multiplies apparent evidential support without multiplying information about the state. The paper proves that no report-only aggregator can generally distinguish replication from independent corroboration.

Actor types are a structural defence against this. HUMAN, AGENT, and SYSTEM observe through fundamentally different cognitive mechanisms — judgment and social cues, pattern-matching and consistency checking, procedural compliance. Their failure modes don't correlate. When a trust score's attestors span multiple actor types, the evidence pool has genuine epistemic diversity, not just organisational spread.

The existing unit diversity signal measures structural independence — are the attestors in different parts of the org? Actor type diversity measures epistemic modality independence — are the attestors using different kinds of cognition to reach their verdicts?

## Additive, Not Multiplicative

I initially assumed actor type variety should multiply the existing unit diversity bonus — a quality signal amplifying the existing breadth signal. The literature pushed back on that.

The ecological diversity framework (Villéger et al. 2008) distinguishes richness, evenness, and disparity. Actor types have high disparity — HUMAN vs AGENT vs SYSTEM are functionally different observation mechanisms, not just different instances of the same kind. Disparity across actor types has independent value even when unit diversity is absent.

A pure multiplier would zero out the actor type signal whenever unit diversity is zero. That's wrong. A human and an AI agent in the same unit, both attesting to an agent's capability, provide genuinely independent evidence — the multiplier formula would throw that away.

The additive formula keeps each axis independent:

```
totalBonus = unitComponent + actorTypeComponent
```

The actor type component is binary: `actorTypeDelta` (default 0.02) when `distinctActorTypeCount >= 2`, zero otherwise. With only three possible actor types, a graduated formula produces no meaningful gradient — the complexity of ratio computation and configuration properties wasn't justified for a signal that's effectively on or off. If the type space expands, graduation can be reintroduced.

## The Enricher Question

The design review caught something I'd missed. My first instinct was to skip the enricher pattern entirely — `attestorType` already exists as a typed field on `LedgerAttestation`, so why copy it into the JSON snapshot? The callback already holds the attestation object; it could inject the value at read time.

The reviewer pointed out the auditability gap. Enricher-written data is persisted in the snapshot JSON — if a trust computation is questioned, you can inspect the stored snapshot and see which actor types were present. Callback-injected data is transient. It also breaks the established pattern: `OrgDistanceAttestationEnricher` and `CapabilityOverlapAttestationEnricher` both write to the snapshot at attestation persist time, and the assessor reads from parsed snapshot maps. Injecting transient data in the callback would mean some snapshot keys are persisted and auditable while others aren't, with no way to distinguish them.

The enricher is fifteen lines. Pattern consistency and auditability are worth fifteen lines.

## The Rename

Adding `distinctActorTypeCount` to `CrossUnitEvidenceAssessment` made the naming dishonest — the record now carries data that has nothing to do with cross-unit evidence. Pre-release is the cheapest time to fix naming before it becomes API versioning debt.

The rename cascade: `CrossUnitEvidenceAssessment` → `EvidenceDiversityAssessment`, `CrossUnitEvidenceAssessor` → `EvidenceDiversityAssessor`, `OrgDistanceUtil` → `SnapshotExtractionUtil`, and the `level` field → `unitDiversityLevel` to make its partial coverage explicit. The record genuinely is evolving toward evidence diversity generally, and the name should reflect that.

![Actor type diversity pipeline](images/2026-11-30-actor-type-diversity-pipeline.svg)

## What's Still Approximate

The design treats all actor type boundaries as equally significant. In practice, HUMAN↔AGENT has stronger epistemic independence than AGENT↔SYSTEM — both automated types share infrastructure and operational failure modes. With only three types and a 0.02 delta, weighted boundaries would add complexity for marginal precision. Filed as #284 for when empirical evidence justifies the refinement.

The bonus uses pure richness (count of distinct types), not evenness. Fifty AI agents and one human gives the same `distinctActorTypeCount` as twenty-five of each. With three possible types, evenness measurement is too noisy to be meaningful. Filed as #285 to revisit if the type space grows.

Both limitations are deliberate simplifications, not oversights. The signal is coarse but correct — having multiple observation modalities in the evidence pool is better than having one, and the system now rewards it.
