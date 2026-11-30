---
layout: post
title: "Closing the Diversity Loop"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [trust, anti-gaming, diversity, pipeline-wiring, cross-repo]
series: issue-267-anti-gaming-observability
---

# Closing the Diversity Loop

The [previous entry](2026-11-29-mdp01-rewarding-diverse-evidence.md) built the diversity bonus infrastructure — `DiversityAssessmentSource`, `SimpleAgentSelector` integration, the graduated bonus formula. But it left a gap: nothing was populating `DiversityAssessmentSource` during trust computation. The bonus existed but had no data to work with.

This session closes that loop.

## The Dependency Problem

The obvious integration point is `TrustScoreComputationService.runComputation()` in ledger — the per-actor loop where trust scores are computed and attestation data is available. But eidos depends on ledger, not the reverse. Ledger can't import `CrossUnitEvidenceAssessor` or `DiversityAssessmentSource` without creating a circular dependency.

The existing precedent was clear: eidos already implements ledger SPIs via CDI. `OrgProximityRelevanceFactor` implements `AttestationRelevanceFactor`. `OrgDistanceAttestationEnricher` implements `LedgerAttestationEnricher`. The pattern is "ledger defines the extension point, eidos provides the implementation, CDI wires them."

## The Solution

A new `TrustComputationCallback` SPI in `ledger-api` — a functional interface called after each actor's trust scores are computed. The service receives the actor's decisions and attestation data, so callbacks have everything they need.

![Pipeline wiring diagram](images/2026-11-30-pipeline-wiring.svg)

In eidos, `DiversityAssessmentTrustCallback` implements this SPI. For each actor it:

1. Extracts `relevanceSnapshot` JSON from each attestation (the same data `OrgDistanceAttestationEnricher` wrote at attestation time)
2. Parses snapshots into `List<Map<String, Object>>`
3. Calls `CrossUnitEvidenceAssessor.assess()` to compute diversity metrics
4. Records the result via `DiversityAssessmentSource.record()`

The callback is `@ApplicationScoped` — CDI discovers it automatically. When ledger's `EigenTrustPriorCacheProducer` assembles the computation service, it injects all `TrustComputationCallback` instances and passes them through. No configuration needed. If eidos org-runtime isn't on the classpath, there are no callbacks and the pipeline runs unchanged.

## Cross-Repo Choreography

This touched two repos: a new SPI and constructor parameter in ledger, plus the callback implementation in eidos. The ledger branch (`issue-261-trust-computation-callback`) needs to merge first so the SNAPSHOT is available. The eidos branch depends on the updated `casehub-ledger-api` artifact.

The pattern of "SPI in the depended-on repo, implementation in the depending repo" keeps both repos independently testable. Ledger's tests pass with an empty callback list. Eidos's tests mock the assessor and source interfaces.

## What This Enables

`SimpleAgentSelector.computeDiversityBonus()` queries `DiversityAssessmentSource.latestAssessment()` at selection time. Before this session, that always returned `UNKNOWN` (the NoOp default). Now, after every trust computation cycle, `DiversityAssessmentSource` contains real diversity assessments per agent. The graduated bonus formula — `baseDelta * breadth * distanceQuality` — finally has data to compute against.

The anti-gaming closure epic (#261) is converging: independence cap (#257) handles the negative signal, observability dashboard (#267) makes it visible, and diversity bonus (#265 + #283) provides the positive counterpart. The remaining items — coordination detection (#264) and actor type variety (#282) — add depth to the detection and assessment dimensions.
