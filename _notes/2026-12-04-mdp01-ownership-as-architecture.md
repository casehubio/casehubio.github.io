---
layout: post
title: "Ownership as Architecture"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [caps, architecture, ownership, refactoring, cognition]
---

# Ownership as Architecture

The CAPS settlement answers a simple question: given this situation and this agent's personality network, what behavioural patterns activate? Three subsystems read the answer — regulation (which strategy to use), coping (which attractor dominates), and situational personality (which modes engage). The settlement is shared infrastructure.

It lived inside `EmotionRegulationTickParticipant`. Regulation was the first consumer that needed it, so it got built there, and the other consumers read it through regulation's accessor. The pattern felt natural at the time. It broke in a way that took a while to notice.

## The Gate Problem

Regulation has conditions. It only acts when the agent feels something strong enough to regulate — the emotion must be present, negative or high-intensity, and the discrepancy above a threshold. These are correct conditions for regulation. They are not correct conditions for settling the personality network.

When the agent felt mild positive emotion — a pleasant exchange, an unremarkable observation — regulation's gate closed. No settlement. Situational personality received empty CAPS activations. The personality network had something to say about the situation (it always does), but the question was never asked because the consumer that happened to host the computation decided it wasn't worth answering.

This is the coupling that grows from embedding a shared computation inside one of its consumers. The consumer's lifecycle gates the computation for everyone.

## First Principles

I traced the data flow to find the right owner. The settlement's inputs are the situation (classifier activations from appraisal) and the social context (trust, distress trajectories, interaction dynamics, social beliefs). None of these come from regulation. They come from shared services that exist independently.

![Before and after the extraction](images/caps-settlement-before-after.svg)

The question that settles the ownership: who should produce a shared computation? The entity that understands the *inputs*, not the entity that understands one particular *use* of the output. The inputs are situation and social context. The output is consumed by regulation, coping, and situational personality for different purposes. The settlement belongs to whoever assembles the situation — which is nobody yet, because the assembly was tangled inside a consumer.

## The Extraction

We built `CapsSettlementParticipant` — a new tick participant registered in the DERIVED phase before regulation. It assembles the full situation input map (classifier + social context), settles the CAPS network once, and publishes a `TickCapsSettlement` artifact. The artifact carries the event ref, inputs, settled activations, rest baseline, attractors, and convergence metadata. Freshness is presence-implies-fresh: the cache clears at tick start, so a non-empty value means this tick.

The social context assembly — `assembleSocialContextInputs()` and `resolveRelationalSchema()` — moved out of regulation entirely. These methods read from shared services (MindMapStore, RegulationTracker, MoodOrchestrator, InteractionDynamics, SocialBeliefs). None of their inputs depended on regulation's own state. The move was clean.

Regulation lost about 160 lines of settlement code and became a pure consumer. It reads the settlement artifact, runs the CAPS cascade to choose a strategy, and teaches the network from the outcome. The learning step (`updateAndSave`) re-settles against the current stored state by design — it doesn't reuse the tick's settlement — so it stayed in regulation where it belongs.

Situational personality lost its `AppraisalAccessor` indirection for CAPS data. It now reads directly from the settlement participant. The accessor was a lie: it claimed CAPS activations came from appraisal, but they were actually sourced from regulation's settlement through a CognitionCore anonymous class that reached into regulation's internal state. The indirection obscured the dependency. The direct read makes the data flow visible.

## What Surfaced

Claude caught a regression during review. The old code loaded `AgentCapsState` from the `SettledSituation` record, where the state was guaranteed non-null by construction. The new code re-loads the state from the engine — which can return null — in a path that then dereferences `capsState.generation()` without a guard. A one-line fix (`&& capsState != null`), but the kind of thing that breaks in production, not in tests, because the race condition is narrow.

The other finding worth noting: `resolveRelationalSchema` ended up duplicated. The settlement participant needs it for social context assembly, and regulation still needs it for shame context resolution. The right fix is to extract it to the existing `RelationalSchemaResolver` utility class, but that's a follow-up — duplication now, extraction later, is the right sequence when both uses are stable.

## The Principle

When a shared computation is embedded inside one of its consumers, the consumer's conditions gate the computation for all consumers. The fix is to give the computation its own lifecycle — owned by an entity that understands the inputs, not one use of the output. Pre-release is the cheapest time to make this move. After release, the coupling becomes an API surface that other consumers depend on, and extraction gets harder with every new consumer that wires through the wrong node.
