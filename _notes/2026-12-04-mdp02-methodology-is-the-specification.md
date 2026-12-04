---
layout: post
title: "The Methodology Is the Specification"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [extraction, methodology, cognitive-engine, personality, audit]
---

# The Methodology Is the Specification

The extraction methodology doc tells the LLM exactly what to extract from biographical text. If a dimension isn't prescribed, it doesn't get extracted. We've been adding cognitive capabilities — situational personality modes, cognitive schemas, 25 PID-5 facets feeding 15 derivation pathways — without updating the instructions the extraction pipeline follows. The re-run was going to produce data shaped by an 18-month-old specification, missing everything we've built since.

The audit found 23 unprescribed dimensions in three tiers. Twelve are already implemented in code — handlers exist, scripts exist, but the methodology doesn't ask for the data. The personality extraction script produces OCEAN, MBTI, Jungian function stacks, all 25 AMPD facets, attachment style, archetypes, and per-mode situational profiles. The `CognitiveDerivationEngine` consumes those PID-5 facets across 15 derivation pathways — AppraisalWeights, MoodBaseline, RegulationDefaults, CopingDefaults, SearchBudgetConfig, RecurringThoughtConfig. Without them, every pathway defaults to neutral. The agent has no personality-driven differentiation.

Another eleven dimensions are planned capabilities where data should be captured now. Moral foundations (Haidt's 6 dimensions), defense mechanisms (Vaillant's 4-level hierarchy), Theory of Mind, risk attitude, temporal discounting. These don't have import code yet, but the extraction is cheap and the re-run is expensive. Capturing data you don't import yet is insurance; re-extracting because you missed something is waste.

![Gap analysis — what the methodology prescribed vs what the engine consumes](images/methodology-gap-analysis.svg)

The methodology grew from 1738 to 2507 lines. Nineteen new sections (§4.17–§4.35), following the same checklist-table pattern as the original sixteen. Updated quality gates, prompt templates, and the worked example. The dead schema audit surfaced six entry record fields that handlers never read — `ProjectEntry.activityRefs`, `CurrentStateEntry.activeGoals`, personality reconciliation data — each filed as a separate wiring issue.

The interesting part isn't the line count. It's what the gap reveals about how cognitive capabilities accumulate. The derivation engine has 15 pathways that depend on PID-5 facets. The personality integrator needs per-mode deltas. The CAPS engine needs topology-aligned input activations. Each system was built, tested, and wired independently. But the extraction methodology — the document that tells the pipeline what data to produce — was written before most of them existed. The systems were consuming defaults instead of biographical signal.

This sets up the epic that follows: implementing extraction scripts for the remaining unprescribed dimensions, then running the pipeline once with the full specification.
