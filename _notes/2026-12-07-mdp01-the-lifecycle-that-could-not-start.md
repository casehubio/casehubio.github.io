---
layout: post
title: "The Lifecycle That Could Not Start"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [prompt-optimisation, routing, cbr, audit, bug-fix]
---

# The Lifecycle That Could Not Start

The prompt optimisation system in agency had a clean architecture — a DSPy-inspired offline batch cycle that auto-improves LLM routing prompts using CBR outcome feedback. Variant selection, A/B testing, quality floor, circuit breaker, consecutive-wins promotion. All the pieces were there, documented, tested individually, and entirely incapable of running end to end.

An audit of the agency repo surfaced the problem. The batch's only path to activating a "control" variant was guarded by `control != null`. An empty store could never produce a first control. The promotion path required both control and experiment to exist. The experiment path required a control to compare against. Circular dependency, hidden in plain sight across three methods that each looked correct in isolation.

The fix was to auto-create a baseline control — empty delta, no examples — when the store has nothing. Simple, but it exposed five more problems in the same lifecycle.

The A/B serving layer had its own issues. `OptimisedFewShotSection` returned null when the selected slot was "experiment" but no experiment existed — no fallback to control. Meanwhile `LlmAgentRoutingStrategy` hard-coded `"control"` as the slot for prompt customisation, so experiment instruction deltas were never served regardless. The system had two independent selections that disagreed, and a hard-coded constant that made the whole A/B mechanism inert.

`SafetyConfig` defined `enabled`, `maxExperimentCycles`, and `circuitBreakerThreshold`. None of them were read. `VariantSelector.recordOutcome()` had no caller. The safety rails existed as data structures with no wiring — the kind of bug that passes every individual unit test because each test mocks the boundary it should be exercising.

The experiment lifecycle had a thrash loop. The quality floor killed an experiment after a single batch below threshold, regardless of sample size. A deterministic optimiser would then recreate the identical variant. The batch would activate it, evaluate it on the same insufficient data, kill it again. The fix was a min-samples gate (don't evaluate until `minVariantOutcomes` outcomes exist) and a content-hash cooldown (track killed variant hashes, skip identical re-creations).

![Prompt optimisation lifecycle — before and after](images/prompt-opt-lifecycle.svg)

The routing signal providers had a different class of bug. `CbrAgentRoutingStrategy` merged `Exclude` and `Escalate` signals as a score of `0.0`. An excluded candidate with a positive experience score could still win. The fix partitions candidates by signal type before scoring — excluded candidates are removed, escalate signals produce an escalation result immediately, and ties are broken alphabetically instead of by `HashMap` iteration order.

`PredecessorAnalyser` was the subtlest one. Its name promised predecessor-aware scoring — "how did this candidate perform when it followed the same predecessor as the current case?" The implementation scored identically to `PlanCompositionAnalyser`. The predecessor's identity appeared in the reason string but never in the score calculation. With both providers active plus `CoordinationSignalProvider`, the same evidence was summed two to three times. The fix reads the actual predecessor from `caseContext._routing.predecessor` and filters historical plan traces to match. When no predecessor context is available, it returns null — which is correct, since silent double-counting is worse than missing a signal.

`LlmTriageHandler` had two problems worth noting. It flattened structured modification values via `asText()`, so a nested JSON object became an empty string — the LLM's structured retry instructions were silently lost. And it never checked `maxAttempts`, so it could return "retry" indefinitely regardless of the caller's configured limit.

The swarm integration had the same A/B inconsistency but across three components. `SwarmCoordinatorBuilder`, `SwarmOptimisedFewShotSection`, and `SwarmOutcomeRecorder` each independently selected A/B slots with different keys. The fix centralises slot selection in `SwarmContext` — selected once during coordinator build, read everywhere. The outcome recorder also leaked: it registered with the app-scoped provider in its constructor and was never deregistered. Auto-closing after recording (the recording is one-shot via `AtomicBoolean`) solves it cleanly.

Twelve findings, twelve fixes, each with a regression test that fails before the fix. The prompt optimisation lifecycle can now bootstrap from an empty store and reach a first promoted control. Whether the optimisation actually improves routing quality is a question for the measurement framework — but at least the machinery runs.
