---
layout: post
title: "Five Bugs the Tests Didn't Catch"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [audit, stigmergy, cognition, testing, observation-dispatch]
---

# Five Bugs the Tests Didn't Catch

The November audit of agency-core turned up five bugs across the stigmergy observation pipeline and the cognitive evolution system. Each one had passing tests. Each one was wrong.

The pattern across all five: the tests verified the API surface worked for the common case. None of them constructed the edge case where the internal data structure matters — duplicate keys in a map, shared mutable state across agents, zero-sample scoring. The bugs were invisible to any test that didn't specifically probe the assumption.

## The HashMap That Ate Observations

`ObservationDispatcher` indexes engine observations by pattern id using a `HashMap`. When the LLM produces two observations with the same pattern id — different evidence chains detecting the same pattern — `put()` silently overwrites the first. The topological sort had the same issue: `LinkedHashMap` keyed by pattern id, last wins.

The fix is multi-value maps in both places. `indexByPatternId` returns `Map<String, List<Observation>>`. The topological sort groups by pattern id for dependency ordering, then expands all observations within each group. The dispatch loop pairs raw and engine observations positionally within each pattern group.

![Before and after: HashMap last-wins vs multi-value map preserving both observations](images/stigmergy-dispatch-before-after.svg)

The positional pairing uses `HashMap.merge()` as a counter — `merge(key, 0, (a, b) -> a + 1)` returns 0 on first call and increments on subsequent calls, giving a per-pattern-id index into the engine observation list. Concise, but I'd have written it differently if readability were the only concern.

## The Combined Summariser That Returned Half Its Data

`LlmSummarisers.combined()` exists to get both observations and actions in one LLM round-trip. It was parsing `LlmObservationResponse` — observations only — and passing `List.of()` for the actions. The method did exactly what the observation-only factory did, wrapped in a different return type.

We added `LlmCombinedResponse` with both `observations` and `actions` fields, changed the invoke call to parse the combined type, and wired both through the existing converters. The `InterpretationBuilder` had `model` and `watchedKeys` fields that were stored and never read — the getters existed but nothing called them. Those are now tested to confirm they're accessible for consumers building `AgentSessionConfig` or `ChangeGatedEmissionPolicy` externally.

## The Buffer That Never Drains

`ChangeGatedEmissionPolicy` suppresses emission until a watched key changes. If no watched key ever changes, the `EventAccumulator` grows without bound. The emission policy replaces `WindowPolicy` in the builder API — there's no automatic size cap.

The fix adds a `maxBufferSize` to the 4-arg constructor. When the buffer hits the bound, `shouldEmit()` returns `true` regardless of watched key state. The 3-arg constructor defaults to `Integer.MAX_VALUE` for backward compatibility.

The issue also claimed empty batches trigger an action LLM call. That's not true — `shouldEmit()` returns `false` for empty buffers on line 29. Closed as not-a-bug.

## One Mood Mapper, Many Agents

`CognitiveEvolutionAdapter` created a single `CircuitBreakerMoodMapper` as a final field. The mapper tracks `previouslyBlocked` as mutable instance state. When `tickIfDue()` runs for agent A (blocked) then agent B (passed), agent B gets a spurious "recovered" mood shift that belongs to agent A.

![Shared mapper leaks state between agents; per-agent ConcurrentHashMap isolates it](images/cognition-state-isolation.svg)

The fix: `ConcurrentHashMap<String, CircuitBreakerMoodMapper>` keyed by agent id. `computeIfAbsent` on each tick. The map grows without eviction — acceptable because agent populations are small and stable in practice.

## Zero Samples Score BEHIND

`MemoryHygieneCapabilityArea.assess()` calls `computeQuality()` without checking sample size. When `sampleSize` is zero, the outcome fields default to 0.0. The quality formula evaluates to 0.4 — which `mapPosition()` maps to `BEHIND`. An agent with no data appears unhealthy and triggers unnecessary improvement proposals.

The fix guards on `minSampleSize` (default 20, matching the proposal source). Below the threshold, `assess()` returns a neutral score (0.5, `AT_PARITY`). No data means no signal — not a bad signal.

A second bug in the same area: `MemoryHygieneConflictStrategy` uses a metadata key called `AGENT_KEY` with value `"agentId"`, but `MemoryHygieneProposalSource.propose()` puts `tenancyId` as the value. The mutex is per-tenant, not per-agent. Since the `ImprovementProposalSource` SPI only receives `tenancyId`, this is an architectural limitation, not a simple naming error. We renamed the constant to `SCOPE_KEY` / `"scopeId"` to match what actually happens, and left true per-agent scoping for when the SPI supports it.

## What Ties These Together

Five bugs, five different packages, one pattern: the common case works, the structural assumption is wrong. A `HashMap` that assumes unique keys. A combined response that only parses half. An emission policy that assumes keys will change. A mapper that assumes one agent. A scorer that assumes data exists.

The tests didn't catch them because the tests were written for the same common case. The audit found them by reading the code and asking "what happens when this assumption breaks?" That question doesn't need runtime — it needs attention to the data structures underneath the API.
