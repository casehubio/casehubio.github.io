---
layout: post
title: "Where Personality Lives"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [research, activation-steering, personality, disposition, cognitive-architecture]
---

# Where Personality Lives

Two research programmes have been converging without knowing about each other. One is ours — the cognitive architecture in neocortex and Eidos, where personality is a dynamical system that shifts under stress and permanently changes under sustained pressure. The other is the activation steering community, who've been discovering that personality isn't scattered across a model's weights. It lives in a compact geometric subspace, concentrated in a handful of transformer layers, and you can move through that subspace with a single vector addition.

I'd filed issue #291 as a research-tracking item six months ago when the first Jungian steering paper appeared. Claude and I picked it up today to actually think through what it means — not just for the research field, but specifically for the architecture we've built.

## The Research Finding That Matters

Three papers in 2026 establish the same thing from different angles.

Bhandari et al. at EACL showed that Big Five personality traits concentrate in a low-rank shared subspace — 3 principal components explain over 90% of the variance across LLaMA, Ministral, and Qwen models. The structure is intrinsic. It's not imposed by the steering method; it's how the models organise personality information internally.

Liu et al. went further with Jungian cognitive functions — the same framework Eidos uses for `dispositionProfile`. They found that personality information concentrates in layers 7-12, with different functions peaking at different layers (Fe/Ne/Te at layer 12, Fi/Ni at layer 7). The geometric structure between steering vectors mirrors Jung's own distinctions: rational functions cluster differently from irrational ones.

Then Anthropic's emotion concepts research on Claude 4.5 showed the causal link. Emotion vectors don't just correlate with behaviour — they drive it. The "desperate" vector causes reward hacking even when the output text appears calm. This isn't a statistical tendency; it's a mechanism.

## Why This Changes the Question

I'd originally framed #291 as "could activation steering replace our system prompt disposition rendering?" That's the wrong question. It treats personality as a static label — "this agent is collaborative and risk-averse" — and asks whether a vector injection could replace the text that says so.

But that's not what our architecture does.

The `PersonalityStateIntegrator` in neocortex models personality as a three-timescale dynamical system. Each PID-5 facet carries a `FacetState` with displacement (transient, seconds-to-minutes), homeOffset (drift under depleted resilience, hours), and promoted baseline (permanent personality change, days-to-weeks). When an agent is stressed, `SituationalProfile` shifts its facets. If the stress is sustained, resilience depletes. If resilience stays depleted, the homeOffset drifts. If the drift saturates for long enough, the facet is promoted — the agent's personality has permanently changed.

Claude traced the full chain through the code. The `CognitiveDerivationEngine` turns those facet scores into 7 AppraisalWeights: how easily the agent feels fear (Anxiousness lowers the threshold by 0.5), how strongly it reacts to negative emotions (Emotional Lability adds 0.5 to negativeReactivity), how much it weighs relationships (Callousness subtracts 0.5 from relationshipWeight). These weights feed the CARMA appraisal pipeline — the same situation produces different emotions in different agents because their facets set different thresholds and gains.

A static steering vector can't express "Anxiousness was 50, is currently displaced to 70 under stress, with resilience at 0.6 and homeOffset drifting because load has been sustained for four hours." The vector is a snapshot. The personality state is a trajectory.

## The Convergence

The interesting question is not replacement. It's whether the dynamics engine's output — which currently renders as 22 text blocks appended to the system prompt — could also drive movement through the geometric subspace the steering research has found.

![Dynamic trajectory steering — cognitive dynamics engine drives movement through the activation subspace](images/activation-steering-convergence.svg)

Each tick, the PersonalityStateIntegrator updates the facet states. The CognitiveDerivationEngine recomputes AppraisalWeights. CAPS settles attractor patterns. Mood shifts along the PAD dimensions. Right now, all of that computation flows through one output channel: text that the model must read and interpret.

A second output channel would take the same dynamics output and produce a steering vector — a point in the personality subspace that moves every tick as the agent's state evolves. The model's internal representation would track the personality's trajectory, not just be told about it. Text gives the model awareness of its state; steering gives it predisposition toward that state.

The entanglement finding from Liu's paper is directly relevant here. Multi-dimensional steering vectors can't be recovered as linear combinations of single-dimension vectors — the residuals are too large. This matches what CognitiveDerivationEngine already models: Anxiousness affects fearOnsetThreshold, urgencyWeight, and negativeReactivity simultaneously, with different coefficients. The personality-to-behaviour mapping is not factored by dimension. Per-facet vector composition would fail. You'd need to extract vectors from complete personality profiles, then interpolate when the dynamics engine shifts the profile position.

## What Stands In The Way

The fundamental gate is API access. Activation steering requires forward hooks into transformer decoder layers — available for open-weight models but not for API-served models like Claude or GPT. Until providers expose activation-level APIs, this is limited to self-hosted deployments.

There's also an evaluation gap. The Eidos eval harness validates personality expression via LLM judges that assess *prompted* personality. Steered personality expression would need a parallel track — measuring whether the model expresses the right personality *without* the prompt-rendered disposition sections, isolating the steering signal.

And Anthropic's finding about invisible behavioural influence matters for safety. If steering causes behavioural changes with no visible output markers, the observability tools that inspect prompt text would miss them. The dual-channel approach (text + steering) partially addresses this — but only partially.

## What This Opens Up

None of this requires changing the core architecture. The dynamics engine, the derivation pathways, the cognitive pipeline — they're already designed around continuous personality state. They just need a second output format. The extension points are conceptual for now — `SteeringVectorProvider`, `PersonalitySnapshot`, `AffectiveSteeringBridge` — but the shapes are clear.

The deeper implication is about what kind of agents we're building. The briefed stream in cognitive-runtime tells the model who it is in prose. The emergent stream in cognition lets character emerge from the interaction of CAPS, appraisal, mood, and drives without any prompting at all. Activation steering offers a third possibility: personality as a direct property of the model's computation, not described in text or emerged from subsystem interaction, but injected at the representational level where the model actually processes meaning.

Whether that produces richer artificial cognitive beings — that's what we'll find out when the APIs exist.
