---
layout: post
title: "When the Network Becomes the Prior"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/ledger]
tags: [trust-scoring, eigentrust, bayesian, empirical-bayes, casehub-ledger]
---

# When the Network Becomes the Prior

casehub-ledger had two trust scores that didn't talk to each other. The
Bayesian Beta model computed `trustScore` from direct attestation history —
how often this actor's decisions were endorsed or challenged. EigenTrust
computed `globalTrustScore` from transitive network position — if A trusts
B and B trusts C, A has a derived signal about C. The Beta score drove
threshold gating. The EigenTrust score sat in a field nobody read.

The original roadmap planned to fix this in two stages: a calibration
layer to map EigenTrust scores onto the Beta scale, then a fusion function
to mix them. I spent time in the literature looking for a viable
calibration approach. The problem is that EigenTrust scores are relative
network shares — they sum to 1.0 across all actors. A score of 0.01 in
a 100-actor network is average, not bad. No existing EigenTrust variant
produces interpretable absolute scores, and the calibration techniques
that work for classifier outputs (Platt scaling, isotonic regression,
Beta calibration) assume the input has probabilistic semantics that
network shares don't have.

The answer was hiding in plain sight. A Bayesian prior is a mathematically
solved mechanism for incorporating external signal into an evidence-based
model. The shrinkage formula handles the mixing automatically:

```
posterior_mean = (κ × prior_mean + n × raw_mean) / (κ + n)
```

With few attestations, the prior dominates — the actor's score reflects
their network position. With many attestations, the prior washes out —
direct evidence wins. No calibration layer. No fusion function. One
algorithm, one score.

## The Prior Derivation

Standard EigenTrust conflates "unknown" with "untrusted." An actor with
no attestation relationships gets a low score — but that's absence of
signal, not evidence of bad behaviour. Only actors significantly below
the uniform share (1/N) have been actively negatively attested by the
network.

The prior mean maps each actor's deviation from uniform through a
sigmoid:

```java
double deviation = eigenScore * actorCount;        // 1.0 = average
double priorMean = 1.0 / (1.0 + Math.exp(-k * Math.log(deviation)));
```

At uniform share: `deviation = 1`, `ln(1) = 0`, `σ(0) = 0.5` — neutral
prior. Above uniform: positive. Below uniform: negative. The sensitivity
parameter `k` is derived from the population's own EigenTrust
distribution, normalising the sigmoid argument to z-scores so that only
statistical outliers receive significantly non-neutral priors.

The prior strength κ — how many "pseudo-observations" the network signal
is worth — comes from empirical Bayes (Efron & Morris, 1975). Method of
moments on the population of well-attested actors' observed trust rates:

```
κ = μ(1 − μ) / σ² − 1
```

High variance across actors → small κ → weak prior (let evidence speak).
Low variance → larger κ → more shrinkage toward the population mean. A
cold-start ramp introduces κ gradually as the population grows past the
minimum threshold, preventing correlated tier transitions when the fitted
prior first becomes available.

## The Pipeline

![Pipeline comparison](images/eigentrust-prior-pipeline.svg)

The pipeline reversal is the structural change that makes this work.
EigenTrust used to run after Beta as a disconnected post-processor. Now
it runs first. No circular dependency — EigenTrust reads attestations
directly, not Beta scores.

```java
public record BetaPrior(double alpha, double beta) {
    public static final BetaPrior UNINFORMED = new BetaPrior(1.0, 1.0);
}
```

The `BetaPrior` record replaces the hardcoded `alpha = 1.0; beta = 1.0;`
in `TrustScoreComputer.compute()`. The existing three-param overload
delegates with `UNINFORMED` — every caller that doesn't know about priors
continues to work unchanged. The EigenTrust-informed prior applies only to
the GLOBAL score pass. Capability scores, dimension scores, and
capability-dimension scores continue with uninformed priors — transitive
network position doesn't map to capability-specific trust.

For the incremental path, `EigenTrustPriorCache` holds the most recently
computed priors from the last nightly batch. `IncrementalTrustUpdateObserver`
reads from the cache on each attestation event. The staleness window is
bounded by the batch interval — EigenTrust network positions are a
population-level signal that changes slowly relative to individual
attestation events.

## What Got Cleaned Up

The `globalTrustScore` field is gone — from the entity, the schema, both
orm.xml files, all four repository implementations, the routing publisher,
the federation export, and every test. `TrustAlgorithm.EIGENTRUST` and
`TrustAlgorithm.HYBRID` are gone. `TrustScoreDetail.mixingWeight` is gone.
In their place: `PriorSource` (UNINFORMED or EIGENTRUST_NETWORK),
`priorAlpha`, `priorBeta` — the prior parameters persisted alongside the
score for EU AI Act Art.22 explainability.

`TrustScoreJob` no longer re-implements the pipeline independently of
`TrustScoreComputationService`. It delegates to the core service and
handles CDI-specific concerns (cache update). One pipeline, not two
drifting copies.

## What This Changes

A consumer reading `trustScore` now gets a score that incorporates
everything the system knows — direct attestation evidence and transitive
network signal, automatically balanced by the amount of direct evidence
available. Cold-start actors get an informed starting point instead of
maximum uncertainty. Well-attested actors are unaffected. There's one
field to read, one threshold to configure, and no separate network score
to reason about.
