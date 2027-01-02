---
layout: post
title: "Classifying What Matters: McAdams in the Consolidation Pipeline"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, consolidation, narrative-identity, mcadams, bioml]
---

# Classifying What Matters: McAdams in the Consolidation Pipeline

The biographical pipeline can author rich psychological narratives — events with felt states, mechanisms, triggers. But it has no way to say which events *matter*. A turning-point and a routine observation look the same once they're graduated into the MindMap. McAdams' narrative identity model gives us a vocabulary for significance, and this work wires it into the consolidation pipeline where it belongs.

## Why Consolidation, Not Authoring

The design review on the BioML metamodel overhaul settled this question before the work began, and the reasoning is worth restating because it shapes everything that follows.

A turning-point is only identifiable relative to surrounding events. An agency theme — self-mastery, empowerment — requires seeing the event in the context of what the agent has experienced before. Per-event authoring classification produces false positives because the authoring LLM sees one event at a time. The consolidation pipeline sees the graduated graph: all the agent's experiences, corroborated and clustered, with valence and entity relationships already resolved.

There's a second argument that matters more for the long term: the same classifier works on BioML biographical memories *and* live agent memories. Both sources get classified by the same phase, with the same taxonomy, measured for the same reliability. An authoring-time classifier would be a separate code path with no shared measurement.

## The Taxonomy

![McAdams narrative classification axes](images/2027-01-02-mcadams-axes.svg)

Four per-memory axes and one period-level axis, all from McAdams' published coding dimensions.

**Narrative role** classifies significance: high-point, low-point, turning-point, wisdom-event, moral-event. Orthogonal to event-type — an `action` can be a `turning-point`. The vocabulary was already defined in `ExperienceAttributeKeys` by the metamodel overhaul; this phase populates it.

**Agency themes** (self-mastery, status-victory, achievement, empowerment) and **communion themes** (love-friendship, dialogue, caring, unity) are scored per event as pipe-separated sets. An event can express both agency and communion — they're independent axes, not a spectrum.

**Narrative arc** is the only period-level classification: redemption (negative→positive valence trajectory) or contamination (positive→negative). It doesn't need an LLM — the graduated nodes already carry pleasure values from their source memories, and the arc is a mechanical observation of the trajectory across a period's events.

**Autobiographical reasoning** classifies reflection-domain memories on a depth spectrum: recall, lesson, perspective-shift, characterological-growth. Where a memory sits on this spectrum tells you how far consolidation has integrated it into the agent's identity.

## Pipeline Position and the SPI

![Consolidation pipeline position](images/2027-01-02-pipeline-position.svg)

The phase sits at `@Priority(55)` — right after `ExperienceConsolidationPhase` (50) graduates memories into MindMap nodes, before `SubThoughtConsolidationPhase` (60) and everything downstream. I chose early placement over late because narrative-role, agency, and communion are inherent to the event's content. They don't need the enriched graph context that comes from later phases. And placing it early means `BehavioralSynthesisPhase` (100) and later phases could eventually consume narrative metadata — a turning-point might weight differently in behavioural learning than a routine observation.

The classifier itself is a `NarrativeClassifier` SPI in `cognition-api`, following the same pattern as `GraduationClassifier` and `SituationClassifier`. A `@DefaultBean` stub returns empty classifications, so the phase wires up and runs without an LLM. The LLM implementation is a separate module for a future issue, exactly like `caps-llm-classifier`. This matters because McAdams achieves ~0.80 inter-rater reliability with trained human coders — the SPI boundary makes it straightforward to measure and calibrate the LLM classifier against that benchmark.

## Period Nodes Don't Exist (Yet)

The one design question that wasn't pre-settled: where does `narrative-arc` go? The spec said "the period's graduated MindMap node" — but `BiomlCompiler.compilePeriod()` creates experience-domain memories, not dedicated MindMap nodes. Not every period description graduates, and there's no guaranteed 1:1 mapping.

![Narrative arc classification via period grouping](images/2027-01-02-arc-grouping.svg)

The solution: group graduated nodes by the `period` attribute their source memories carry (set by the BioML compiler), classify the valence trajectory across the group, and stamp `narrative-arc` on every node in the group. No new node types, works with what exists.

The arc classifier is deterministic — `ExperienceConsolidationPhase.sign()` already classifies pleasure values as positive/negative/neutral. Nodes within a period group are sorted by `source-memory-id` (monotonic, so chronological) to ensure a stable trajectory direction. I caught a nondeterminism bug here during testing: MindMap search order doesn't match insertion order, so without explicit sorting the first/last node in a period group was arbitrary. The sort fixed it.

## What's Next

The phase is wired and running with the default stub. Every graduated node gets `narrative-role: none` until an LLM-backed classifier replaces the stub. When that arrives, the per-memory axes become a single LLM call per node — the SPI was designed to return all axes at once.

The reliability measurement is the interesting part. McAdams' ~0.80 inter-rater benchmark gives us a concrete target. The SPI boundary means we can measure classifier reliability without touching the consolidation phase — swap the implementation, run the same memories through, compare outputs. That's the kind of measurement the cognitive pipeline hasn't had for any of its classification steps yet.
