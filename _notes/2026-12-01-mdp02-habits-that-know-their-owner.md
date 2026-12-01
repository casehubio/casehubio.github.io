---
layout: post
title: "Habits That Know Their Owner"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, habits, personality, testing, CAPS]
---

# Habits That Know Their Owner

The habit system (#597) shipped with a global configuration: one `HabitConfig` for every agent. Same threshold for habit formation, same arousal onset for suppression, same everything. An impulsive character and an anxious one would develop and break habits identically. That's wrong — impulsive people form habits faster, and anxious people maintain habitual responses under higher arousal because their baseline arousal is already elevated.

Three pieces of work landed today to close that gap.

## Per-agent habit derivation

`HabitDefaults` is a new record in `cognitive-index` — three nullable fields: `habitThreshold`, `arousalOnset`, `arousalWidth`. Null means "use the global default." The derivation pathway in `CognitiveDerivationEngine` maps PID-5 facets to these fields: Impulsivity lowers the threshold (fewer repetitions needed to crystallise a habit), Anxiousness raises the arousal onset (the agent keeps acting habitually at higher arousal levels, because for an anxious character that arousal is closer to baseline).

![Per-agent habit derivation pathway](images/2026-12-01-per-agent-habit-derivation.svg)

The derivation follows the same pattern as `CbrStrategyDefaults` and `SocialCognitionDefaults` — disposition axes set the base, PID-5 facets modulate. The fields live in `BehavioralDefaults`, which already carried curiosity, temporal focus, social cognition, and CBR strategy. Adding a fifth field was mechanical. The resolution lives in `BehavioralPromptSection.resolveHabitConfig()`: it reads the agent's derived `HabitDefaults` from `EffectiveCognitiveDefaults` and merges with the global `HabitConfig`, field by field.

What made this clean was the existing derivation infrastructure. The 15th derivation pathway slotted into the same `derive()` method, the same `Ctx` tracing, the same merge semantics. No new patterns needed — just new content in existing patterns.

## The accessor chain that wasn't tested

The integration test for the habit rendering path (#1265) found something worth documenting. The habit system has a chain of lambda captures inside `CognitionCore.promptSectionsInternal()`: `appraisalParticipant::freshInputActivations` feeds the classification vector, a mood-reading lambda feeds the arousal context, and a topology-derived map feeds competition groups. All three are captured at section-construction time and called at render time.

The unit tests covered each piece — `HabitReliabilityComputer` with direct inputs, `BehavioralPromptSection` with stub lambdas. What they didn't cover was whether the lambda captures actually worked when `CognitionCore` wired them. The `freshInputActivations` accessor is timing-sensitive: it returns data only on the tick that produced the appraisal (the `freshThisTick` set is added after appraisal and cleared at the start of the next tick). If the capture is wrong or the timing is off, the habit path silently returns empty and falls through to tendency rendering. No error, no log, no failure — just the wrong output.

The integration test assembles a minimal `CognitionCore` via `CognitivePipelineBuilder` with in-memory stores, a `RuleBasedSituationClassifier`, and `HabitConfig(enabled=true)`. Two methods: one ticks with low arousal and asserts "without thinking" appears in the rendered prompt; the other pushes mood to high arousal first and asserts the automatic framing is absent.

## Longitudinal validation

S15 in `cognition-longitudinal` runs the full consolidation pipeline — 200 experience memories over 10 simulated days, with experience graduation and behavioural synthesis after each day. The consolidation creates BEHAVIORAL subgraph nodes with situation fingerprints, strength, and source counts — the data the habit path reads at render time.

Six scenarios: habit formation (repeated threat experiences produce behavioural rendering), arousal override (high arousal suppresses it), context discrimination (a different situation type doesn't trigger the threat habit), extinction (strength doesn't increase when experiences change), and personality contrast (ANXIOUS_CAUTIOUS and BOLD_CALM profiles produce different behavioural patterns from the same input). The personality contrast test verifies that the derivation engine's personality-dependent CAPS initialisation produces measurably different crystallised attractors — not just different thresholds.

A code review caught that the test methods shared mutable static state without ordering guarantees. JUnit 5 doesn't guarantee method order, so the tests could have been order-dependent and intermittently failing. `@TestMethodOrder(OrderAnnotation.class)` fixed it. The kind of thing that works on your machine for months and breaks the first time CI randomises method order.

## What this opens up

The per-agent derivation is the foundation for two items still in the queue: implementation intentions (#1260, where a goal can override a habit) and habit replacement training (#1261, where a counter-habit is explicitly formed). Both need per-agent thresholds to work — a character that forms habits easily should also be able to override them more readily with deliberate intention, and the threshold for the counter-habit should be personality-appropriate. The derivation pathway is now in place for those to build on.
