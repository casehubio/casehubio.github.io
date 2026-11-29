---
layout: post
title: "Making the Anti-Gaming Countermeasures Visible"
date: 2026-11-27
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [trust, anti-gaming, observability, attestation-relevance]
series: issue-267-anti-gaming-observability
---

# Making the Anti-Gaming Countermeasures Visible

The anti-gaming countermeasures in the attestation relevance pipeline have been accumulating over the last few sessions — independence caps, evidence diversity thresholds, credibility flags. They all work, they all have tests. But they're invisible to operators. The independence factor caps same-unit attestation share at 60%, downweights when exceeded, and nobody can tell how often that's firing, for which agents, in which tenancies. The countermeasures are running but you can't see them running.

This session addressed that: a `TrustObservabilityCollector` SPI that records per-computation signals from the factors, with an in-memory accumulator that exposes structured snapshots for dashboards.

## The Transient Signal Problem

The interesting design question wasn't "should we have metrics" — it was "where does the data come from." The anti-gaming pipeline produces two fundamentally different kinds of data:

**Transient signals** — the independence factor computes same-unit share and decides whether to activate the cap on every trust computation. That ratio, that decision — they exist for the duration of `assessBatch()` and then they're gone. The `DefaultCrossUnitEvidenceAssessor` classifies evidence as DIVERSE, HOMOGENEOUS, or UNKNOWN, returns the result, and the classification metadata vanishes. If you want to know how often the cap fires, you need to catch that data as it flows past.

**Persisted signals** — credibility flags like `COLLUSION_SUSPECT` are already stored on attestations in the ledger. They're queryable right now. `SELECT credibility_flag, COUNT(*) FROM attestation WHERE tenancy_id = ? GROUP BY credibility_flag` gives you the distribution without any new recording infrastructure.

I initially considered a unified real-time recording path for everything, but that falls apart on first principles. Recording credibility flags into a separate collector duplicates data that's already in a durable store. The union type bloats to accommodate structurally different signal shapes. And you're adding write overhead for data you could just read.

The cleaner design: record transient signals via the collector SPI, query persisted signals from existing tables. The dashboard joins both.

![Signal flow architecture — transient signals recorded via collector, persisted signals queried directly](images/observability-signal-flow.svg)

## What Gets Recorded

Two signal types, both sealed records implementing `TrustObservabilitySignal`:

**`IndependenceSignal`** — recorded by `IndependenceAwareRelevanceFactor` after `assessBatch()`. Carries same-unit count, cross-unit count, same-unit share (the ratio), whether the cap activated, and the applied weight. Also carries `capabilityTag` and `trustDimension` from the `AttestationRelevanceContext` — the snapshot aggregation doesn't break down by capability yet, but the data is there for when it's needed.

**`DiversitySignal`** — recorded by `DefaultCrossUnitEvidenceAssessor` after `assess()`. Wraps the existing `CrossUnitEvidenceAssessment` record rather than duplicating its fields. The reviewer caught that duplication in the first draft of the spec — a type that carries sameUnitCount, crossUnitCount, unknownCount, and level when an identical record already exists in the API is a code smell even at the design stage.

The collector SPI (`TrustObservabilityCollector`) follows the CDI ladder that every other eidos SPI uses: NoOp POJO in eidos-core, `@Produces @DefaultBean` in `EidosCoreProducer`, `@Alternative @Priority(1)` in-memory implementation in persistence-memory. The in-memory implementation uses `AtomicLong` and `DoubleAdder` accumulators keyed by tenancy and agent — counters grow monotonically, no windowing, no TTL. Standard Prometheus pattern where the dashboard computes rates from counter deltas.

## The SPI Change

`CrossUnitEvidenceAssessor.assess()` previously took only `List<Map<String, Object>> snapshots` — no context about which agent or tenancy was being assessed. To record a `DiversitySignal`, the assessor needs `tenancyId` and `scoredAgentId`. Since the SPI has zero callers within eidos (verified via find-references) and we're pre-release, we changed the signature directly rather than adding a backward-compatibility overload.

The callers are in the engine and ledger — mechanical migration since they already have both values when they call `assess()`. A separate ledger issue will land that migration alongside this branch.

## What This Opens Up

The dashboard endpoint itself is a consumer concern — eidos provides the structured data, the host app decides how to surface it. But the signals are there now. An operator can query the collector for a tenancy snapshot and see: how often the independence cap fires (activation rate = `independenceCapActivations / independenceComputationCount`), the average same-unit share across computations, and the diversity level distribution. Per-agent breakdowns are in the snapshot. Per-capability breakdowns are deferred but the signal records carry the data.

The credibility flag query (the persisted side) is a separate ledger issue that lands when this branch lands. Once both are in place, a single dashboard endpoint can answer "are the anti-gaming countermeasures working and are they over- or under-correcting?" — which is the question the epic set out to answer.
