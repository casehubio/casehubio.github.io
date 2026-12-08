---
layout: post
title: "Derive the Shape, Observe the Content"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, derivation, affinity, personality, synthetic-agents]
---

# Derive the Shape, Observe the Content

The affinity system had all its parts but nothing was wired. `AffinityProfile`, `SeededAffinity`, `RewardProfile`, the enums, YAML parsing, `BehavioralDefaults` integration — all existed. `SyntheticGraphWriter.writeAffinityGoals()` existed too, sitting orphaned in the codebase, never called by the generator. The data model was complete and inert.

The question for #543 was what to derive and what to leave authored. Disposition axes predict a lot about an agent — we already derive 15 things from them in `CognitiveDerivationEngine`. The temptation was to derive domain affinities too: bold agents like strategy, cautious agents like methodology. But that reasoning collapses on first principles.

Disposition predicts how you pursue interests, not which interests you have. A bold autonomous agent could love mathematics, visual art, or competitive strategy equally — their disposition says nothing about which. What disposition does predict is the *shape* of reward processing: how quickly they need feedback, how much novelty they seek, how much satisfaction they get from mastery. That's `RewardProfile` — `feedbackSpeed`, `noveltyDemand`, `masterySatisfaction`. Three enums, each thresholded from a continuous score.

The research spec called this "derive the shape, observe the content." Shape from disposition, content from experience or explicit authoring. It's a clean separation that keeps the derivation engine doing what it's good at — mapping personality dimensions to behavioural parameters — without pretending it can predict preferences.

## The derivation pathway

The implementation follows the existing pattern exactly: canonicalise disposition axes, look up base values from axis maps, apply PID-5 facet modifications, clamp to [0,1], threshold into an enum.

`feedbackSpeed` combines risk appetite (bold → 0.8, conservative → 0.2) with rule following (flexible → +0.15, strict → −0.15). PID-5 Impulsivity pushes faster, Rigid Perfectionism pushes slower.

`noveltyDemand` runs on risk appetite alone for the base. Risk Taking and Impulsivity push higher; Withdrawal and Anxiousness push lower.

`masterySatisfaction` runs on rule following (strict → 0.8, flexible → 0.35). Rigid Perfectionism and Perseveration push higher; Impulsivity pushes lower.

The coefficients landed at 0.3 for primary facets and 0.2 for secondary — matching the codebase pattern. I'd started at 0.10–0.15, which looked reasonable in isolation but couldn't cross the 0.33/0.67 enum thresholds. A single facet at 0.15 coefficient shifts the continuous score by 0.06 — not enough to change a MODERATE to a FAST. The existing derivations use 0.2–0.4 (deriveSocialCognition uses 0.4 for Suspiciousness), so 0.3/0.2 fits.

## The authored profiles

Each production persona got two seeded domain affinities grounded in its character concept. Bold-strategist: strategic-analysis and innovation. Stoic-mentor: mastery-and-competence (intellectual) and philosophical-reflection. Thorough-planner: systematic-analysis and mastery-and-competence (methodological). Pragmatic-assistant: practical-problem-solving and interpersonal-effectiveness.

These are content, not shape. No derivation engine could have predicted that the stoic mentor wants to "understand principles that govern effective action" — that's character authoring, and it belongs in the YAML.

## Wiring the orphan

The generator change was one `if` block: check for a non-empty affinity profile, call `writeAffinityGoals`, pass the count into `GenerationResult`. The method already existed with the right signature. `GenerationResult` already had an `affinityGoalsCreated` field, hardcoded to 0.

The interesting part was a `BehavioralDefaults.mergeWith()` interaction. Because `derive()` now produces a non-null `AffinityProfile` (with a derived `RewardProfile` and an empty seeded list), the merge semantics changed: explicit-wins-over-derived means the derived profile takes precedence over null but loses to an explicitly authored one. A test that was building its defaults through `mergeWith` broke in the full build because the derived profile's non-null status blocked the explicit seeded affinities from coming through. The fix: construct `BehavioralDefaults` directly instead of relying on merge to override a field that was formerly null but is now always populated.

The pipeline is now end-to-end: disposition → derived `RewardProfile` → merge with authored seeded affinities from YAML → goal nodes in the MindMap during synthetic generation.
