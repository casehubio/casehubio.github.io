---
layout: post
title: "The Goal Chain Goes Live"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [goal-model, pre-flight, signal, step-types, lifecycle]
---

# The Goal Chain Goes Live

Signal has had goal YAML files for weeks — six of them, describing a dependency chain from "install signal-cli" through "register a phone number." The build extension discovered them, validated the graph, and then did nothing with them at runtime. The setup path still ran through `DependencyResolver` and `setupPlaybook`, the old manifest-driven approach that knows about capability requirements but not about goal satisfaction or backward chaining.

We wired the goal model into the connector lifecycle. `GoalBackedPreFlight` is a new CDI bean that takes a target goal name, resolves the full dependency chain via `GoalResolver`, checks which goals are already satisfied via `ConditionProbeEvaluator`, and hands the unsatisfied remainder to `GoalPreFlightAdapter` to produce a flat `PreFlightSequence` — an ordered list of setup steps the orchestrator can walk.

![Goal-backed pre-flight resolution flow](images/goal-preflight-resolution-flow.svg)

## Build time populates, runtime resolves

The split matters. Goal definitions are static — they come from YAML files baked into connector jars. The build extension already discovered them into `GoalBuildItem`. We added two new build steps: `registerGoalRegistry` populates an `InMemoryGoalRegistry` from those definitions, and `registerGoalBackedPreFlight` creates the resolution service. Both fire only when goal YAMLs exist on the classpath, so connectors without goals — the majority — see no change.

Runtime is where the interesting work happens. `GoalResolver` does GOAP planning when cost metadata is present. Signal's phone acquisition has two paths: `signal-phone-manual` (cost 1, user provides a number) and `signal-phone-from-provider` (cost 2, automated via SMS provider). The planner picks the cheaper path. `ConditionProbeEvaluator` checks each goal's `satisfiedWhen` block against the actual runtime state — if signal-cli is already installed and running, those steps drop out of the sequence.

The existing `DependencyResolver` + `setupPlaybook` path is untouched. `GoalBackedPreFlight.resolve()` returns `Optional.empty()` for goals not in the registry, and the caller falls back to the manifest path. Both routes coexist in the same deployment.

## Step types that belong in connectors, not platform

The goal chain references step types like `wait-for-sms` and `select-number` — domain concepts that don't belong in platform's generic infrastructure alongside `json-rpc` and `capability-check`.

`WaitForSmsPlugin` already existed in `mobile-spi` — it polls `MobilePlatform.sms().listMessages()` for a message matching a regex pattern, with a configurable timeout. But it required an explicit `provider` param, and the Signal goal YAML doesn't specify one. We made `provider` optional: when absent, the plugin auto-discovers the first SMS-capable provider from `MobilePlatformService`. A `capture` param was added for the step runner to map the matched group to a named output variable.

`SelectNumberPlugin` is new. It iterates configured telephony providers, queries `MobilePlatform.numberInfo().listNumbers()`, and filters by capability. The Signal goal uses it to pick an SMS-capable number from whatever provider is configured — Numbrrs for real UK SIM numbers, or any future provider that implements the `NumberInfo` capability.

## What this opens up

The setup wizard can now ask `GoalBackedPreFlight` for a step sequence instead of hard-coding connector-specific flows. Each `PreFlightStep` carries its goal name, step type, and params — enough for a UI to render the right component: a credential form for `prompt-field`, a spinner with countdown for `wait-for-sms`, a picker for `select-number`. The wizard becomes data-driven, and adding a new connector's setup flow is writing YAML, not code.
