---
layout: post
title: "The Agent That Already Knows Itself"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, caps, seeding, cold-start]
---

# The Agent That Already Knows Itself

An agent with a disposition profile but no experience history is flat. The drive system, CAPS topology, and consolidation pipeline are all present from tick one — but they operate over empty stores. No memories to retrieve. No graduated beliefs to reference. No crystallised attractors for the prompt to render. The agent has a personality on paper and nothing in its head.

The gap isn't infrastructure. It's content. The pipeline can process cognitive material fine. It just has none to process.

## What the generator does

The synthetic graph generator takes a `CognitiveDefaults` profile and a set of `DispositionAxes` and populates the agent's MindMap, Memory, and CAPS stores as if it had already lived through a set of formative experiences. No biography required — the disposition itself is the source.

The key design question was how to derive meaningful content from disposition parameters without falling into keyword mapping. High anxiousness doesn't map to a single template string. High anxiousness with high risk-taking produces a fundamentally different pattern than high anxiousness with low risk-taking — the first is approach-avoidance conflict, the second is avoidance. A template library indexed by individual axes misses these interactions entirely.

![Synthetic graph generation pipeline](images/synthetic-graph-pipeline.svg)

## CAPS as the semantic backbone

The answer was already in the codebase. The CAPS topology — 112 nodes, 200 weighted connections, 9 competition groups — computes exactly these interactions. When you settle the network against a situation with a given disposition's connection weights, the attractor pattern that emerges accounts for the full multi-dimensional profile. The topology does the semantic work; the generator reads the result.

The pipeline settles 16 archetypal situations derived programmatically from the topology itself — two high-contrast representatives per input category (relationship, threat, achievement, social, resource, autonomy, consequence, social context). For each situation where a strong attractor emerges, the generator plans a seed content unit: a formative memory, a cognitive belief, and optionally a behavioural attractor node.

The important distinction: rules operate over values that the CAPS settler has already computed — activation levels, competition group winners, attractor strengths. The LLM generates prose text from these structured records. Templates serve as fallback when no LLM is available. The rules don't try to understand language; the LLM doesn't try to determine structure.

## What the stores look like after

A generated agent gets:

- **Formative experience memories** — metacognitive self-observations like "I've learned to be careful about how quickly I open up to people." Not domain-specific. The agent discovers domain interests through real interaction.
- **COGNITIVE subgraph nodes** — graduated beliefs with `provenance=cognitive-seeding` and `cognitiveKind=synthetic-seed`, matching the consolidation pipeline's output conventions.
- **BEHAVIORAL attractor nodes** — crystallised patterns with `CapsGenerated` trait and the same property keys (`caps-node-id`, `category`, `dominant-input`) that `BehavioralSynthesisPhase` uses. Strong enough attractors get created; weak ones don't.
- **Affect trajectory** — six PAD data points spanning a synthetic week, centered on the mood baseline with perturbations from the strongest attractor patterns.

The generator is idempotent — it checks for existing `cognitive-seeding` provenance before writing anything.

## The avatar bank pattern

Since the generator writes through store SPIs, the avatar bank is a composition: generate into in-memory stores, then snapshot via the existing `Snapshottable` machinery, then serialize via `WorldJson`. Pre-computed avatar profiles keyed by disposition fingerprint. Instant population for testing, game NPCs, or cold-start.

A bold/autonomous/flexible profile and a conservative/directed/strict profile produce measurably different cognitive graphs — different dominant attractors, different PAD values, different behavioural nodes. The personality contrast test verifies this directly.

## What comes next

This sits between two other pieces. Issue #499 (behavioural template extraction) produces richer input — Tier 2 schemas with felt-texture that the generator could use instead of raw disposition axes. Issue #1254 (cold-start seeding) is the consumer — it decides which source to use and wires the generator into the agent lifecycle at first contact. The `SeedTextGenerator` interface is the extension point: when an LLM-backed implementation arrives, the template fallback stays for deterministic avatar bank generation while runtime cold-start gets varied, natural-sounding prose.
