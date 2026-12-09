---
layout: post
title: "The Wizard Sees the Graph"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [goal-graph, setup-wizard, planner, step-rendering, lit]
series: issue-428-goal-graph-api-external
---

# The Wizard Sees the Graph

The setup wizard was lying to the user. It showed a linear chain of steps — capability, credentials, connectivity, ready — connected by sequential edges that the code constructed by iterating adjacent pairs. The actual dependency structure is a DAG with diamond dependencies, alternative resolution paths, and capability requirements that chain through multiple providers. The UI was showing the reader a hallway when the real structure was a building.

The root cause: `GoalBackedPreFlight.resolve()` calls `GoalPlanner.plan()` to get a `ResolvedGoalGraph` — the full dependency DAG with typed edges — and immediately discards it, flattening to a `PreFlightSequence` for the step executor. The graph existed. Nobody was looking at it.

## From synthetic chain to real graph

The fix is to call the planner in `connectorSetupStatus` and use its output directly. `GoalPlanner.plan()` returns a `ResolvedGoalGraph` — a list of `ResolvedGoal` nodes (each carrying the `GoalDefinition` with its provides, requires, and achieve steps) and a list of `GoalEdge` entries (each carrying the parent, child, and the specific `GoalRequirement` that creates the dependency).

We mapped this to the existing `SetupStatusResult` DTOs rather than creating a parallel API. The `GoalNode` record gains three fields — `provides`, `requires` (as typed `RequirementNode` records), and `achieveSteps`. The `SetupEdge` record changes from `impact` (a synthetic DESTRUCTIVE/CHECK/NONE classification) to `type` and `label` — where type is `named`, `capability`, or `lifecycle`, and label is the requirement name that created the edge.

![Before and after: synthetic chain vs real dependency graph](images/graph-vs-chain.svg)

The lifecycle nodes — credentials, connectivity, setup, ready — stay. They aren't in the goal graph because they're setup-wizard concerns, not goal-system concerns. They attach to the graph's terminal goal via `lifecycle`-typed edges and chain sequentially from there. The graph is real where the planner owns it; synthetic only where it has to be.

When the planner isn't available (null injection) or throws a `GoalPlanningException` (circular dependencies, missing goals), the code falls back to the old manifest-based construction. The graph is best-effort — a planner failure degrades the UI to the linear chain, it doesn't break the wizard.

## Step rendering

A graph with no interactive steps is still just a status display. The achieve blocks in goal YAML files declare step types like `prompt-field`, `wait-for-sms`, `json-rpc`, and `select-number` — each one a different kind of user interaction. The wizard needed to render these as actual components, not generic status messages.

The challenge is that step params can contain interpolation expressions with credential references (`${number}`, `${verification.code}`). Dumping the full params map into the UI would leak sensitive data. We added `uiParams` to `WizardStep` — a filtered subset per step type. Each type declares an allowlist: `prompt-field` exposes `name`, `label`, `placeholder`, `required`; `json-rpc` exposes nothing. The filtering is a static switch in Java, not a configuration surface — if a step type isn't in the allowlist, it gets empty params.

Five Lit web components cover the seven step types by grouping on interaction pattern rather than type name. `setup-step-prompt` handles both `prompt-field` and `credential-input` (they're both labelled input forms). `setup-step-auto` handles both `json-rpc` (hidden) and `capability-check` (spinner with capability name). A `setup-step-renderer` dispatcher maps the step type to the right component.

The dependency wizard's `setup` case — previously a static "Run the setup playbook" message — now renders a step progress bar and delegates to the renderer for the current active step. When a step completes, the wizard re-fetches the graph, the evaluator checks probes against updated state, and the UI reflects the change.

## What the user sees now

The setup wizard for Signal shows the full dependency tree: `signal-cli-installed` → `signal-cli-running` → `signal-registered`, with `signal-phone-manual` providing the `signal-number` capability via a separate branch. When Numbrrs becomes configured and Signal's SMS requirement resolves, the user sees the connection — why they were asked for it, what it unlocked. The graph makes the wizard feel like a map instead of a form.

Re-evaluation is implicit. The `GoalStateEvaluator` checks condition probes from scratch on every `connectorSetupStatus` call. The UI just re-fetches after the user does something — stores credentials, completes SMS verification, runs a setup step — and the graph updates. No explicit trigger endpoint, no WebSocket push, no session state. Stateless polling that happens to be correct.
