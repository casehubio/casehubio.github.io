---
layout: post
title: "Not All Diversity Is Equal"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [trust, diversity, actor-type, epistemic-independence, weighted-boundaries]
series: issue-282-actor-type-diversity
---

# Not All Diversity Is Equal

Continuing from [Different Eyes, Different Evidence](2026-11-30-mdp02-different-eyes-different-evidence.md), which added actor type variety as a diversity dimension. That session's design was deliberately simple — a binary gate that applied a flat bonus whenever two or more actor types were present. The spec noted a limitation: all type transitions were treated as equally epistemically significant.

That limitation became today's work. HUMAN↔AGENT and AGENT↔SYSTEM are not the same kind of diversity.

## The Asymmetry

A human reviewing a contract and an AI agent reviewing the same contract arrive at their conclusions through uncorrelated mechanisms. The human brings judgment, social cues, domain intuition. The AI brings pattern matching across training data, consistency checking, statistical inference. When both flag the same clause as risky, that's genuine convergent evidence — the failure modes that would cause one to miss the problem don't apply to the other.

An AI agent and a system service, by contrast, often share infrastructure. Same cloud provider, same SDK versions, same network path, same failure domain. When both produce the same attestation, the apparent independence is thinner than it looks. A provider outage, a corrupted dependency, a systematic bias in the training pipeline — these can silently correlate their outputs in ways that org-unit distance alone can't detect.

The Bara 2026 paper on epistemic Sybil resistance makes this precise: provenance chain independence depends on mechanism type, not just organisational separation. Different observation mechanisms with uncorrelated failure modes produce genuinely independent evidence. Shared infrastructure produces correlated evidence that looks independent.

## Three Pair Weights

The design question was how to quantify this. I landed on fixed constants — three numbers that reflect the epistemic properties of each type transition:

![Weighted actor type boundaries](images/weighted-actor-type-boundaries.svg)

HUMAN↔AGENT gets full weight (1.0) — fundamentally different cognitive mechanisms with no shared failure modes. HUMAN↔SYSTEM gets moderate weight (0.7) — different mechanism types, but SYSTEM is deterministic and narrow, so the independence is real but less informative. AGENT↔SYSTEM gets low weight (0.3) — both software, shared infrastructure, correlated outage modes. Not worthless — there's still some independence — but far less than the other pairs.

The selector computes `actorTypeDelta × strongestPairWeight`. An agent whose attestors include a human and an AI gets the full 0.02 bonus. An agent with only AI and system attestors gets 0.006 — a 70% reduction from the flat gate.

## Why Constants, Not Config

The initial design had three MicroProfile Config properties for the pair weights. The decision review pushed back on this, and correctly so.

These weights are epistemic properties of the type system. HUMAN↔AGENT independence doesn't vary by deployment — it's a fact about how biological cognition and statistical inference relate. Making the weights configurable suggests they're operational knobs someone should tune per environment. They're not. If the numeric estimates turn out wrong, that's a code change — a deliberate re-evaluation of the epistemic model, not a property file edit during a deployment.

The sole config knob is `actorTypeDelta` (default 0.02) — how much to reward diversity at all. That IS a policy decision: some deployments might want diversity to matter more or less in ranking. The separation: *what* to reward = configurable. *How* to measure = fixed.

## The Type Safety Improvement

The assessment record previously carried `int distinctActorTypeCount`. The weighted lookup needs to know *which* types are present, not just how many. I replaced the count with `Set<ActorType>` — the actual enum from `casehub-platform-api`.

This forced a choice the decision review surfaced: keep both fields (the set and the count) for convenience, or remove the count since it's derivable as `actorTypes().size()`. We removed it. Keeping both creates an unvalidated semantic invariant — the count must equal the set's size, but nothing enforces that. Pre-release, with zero external consumers, this is the right time to break a redundant field rather than carry it forward as API debt.

The cascade touched 13 files across four modules. `SnapshotExtractionUtil.extractActorType()` now returns the `ActorType` enum instead of a raw string, with null-safe handling of unrecognised values. `DefaultEvidenceDiversityAssessor` collects into an `EnumSet<ActorType>`. The selector reads the set and runs its pair-weight lookup.

## A Cardinality Assumption

The whole design — the direct lookup, the fixed constants, the absence of pair-enumeration logic — assumes `ActorType` has exactly three values. If it grows to four, the pair count grows from 3 to 6, and the lookup approach needs re-evaluation. We added a test that asserts `ActorType.values().length == 3` with a message explaining why. If someone adds a fourth type, the test fails and points them at the weighted pair logic. The assumption is explicit, not buried.

The interesting thing is that this cardinality constraint isn't just an implementation shortcut. With three types, max-weight aggregation is epistemically correct: when the strongest pair has perfect independence (1.0), adding a third type with weaker relationships can't improve on perfect independence. The maths works out — the probabilistic complement always equals 1.0 when any pair weight is 1.0. If the type space grows and no pair is fully independent, a different aggregation might be needed.

For now, three types with well-understood relationships is a stable system. The design handles it cleanly. When reality changes, the test will tell us.
