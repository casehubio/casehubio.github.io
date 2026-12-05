---
layout: post
title: "From Spec to Accordion: Building the Dependency Wizard"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [setup, ux, implementation, dependency-resolution, lit, accordion]
series: issue-404-setup-wizard-ux-dependency
---

# From Spec to Accordion: Building the Dependency Wizard

[Previously](2026-12-05-mp02-accordion-ancestry-setup-wizard.md), we designed the accordion ancestry pattern for setup wizards with dependency chains. The spec was done — collapsed rows showing depth, expanded node showing breadth, `pages-goal-progress` for the active connector's goals. This session turned that into working code.

## The Recursive Bit

The design called for a `DependencyNode` that mirrors `SetupStatusResult` but nests arbitrarily. Signal needs SMS capability. SMS is provided by Numbrrs. If Numbrrs needed something else, that would nest further. The data model is straightforward — a record that contains a list of itself:

```java
public record DependencyNode(String connectorId, String reason, String status,
                             List<GoalNode> goals, ActiveGoalContent activeGoal,
                             List<DependencyNode> dependencies) {}
```

The interesting part is the resolution. `connectorSetupStatus()` already builds the goal chain for a single connector — capability nodes, credential nodes, setup playbook, ready state. To populate the dependency tree, I extracted a `resolveDependencies()` method that walks both the manifest's `requires` declarations and the goal graph's resolution candidates, finds unconfigured providers, and recursively calls `connectorSetupStatus` for each one.

Cycle detection uses a `visited` set passed down through the recursion. Each branch gets its own copy so sibling connectors don't block each other — `new HashSet<>(visited)` before the recursive call.

![DependencyNode recursion and accordion UI mapping](images/dependency-node-recursion.svg)

## The Token Problem

Claude caught something in the review that would have been a silent failure in production. The credential form in wizard mode had `token=""` hardcoded. The wizard fetches the dependency graph via `GET /setup-graph`, which returns `SetupStatusResult` as JSON — no session token anywhere in that response. When a user fills in Numbrrs credentials and hits submit, the form fires a `credential-submit` event carrying an empty token. The backend rejects it with 400.

The fix was a new endpoint: `POST /submit-credentials-for?connector=numbrrs`. It accepts a connector ID directly, creates a session internally, stores the credentials, and returns the updated `SetupStatusResult`. The wizard never needs to know about tokens — it submits by connector ID and gets back the refreshed graph for optimistic UI updates.

The old token-based endpoint stays for backward compatibility with the server-rendered form flow.

## Accordion State

The Lit component manages two pieces of state: a stack of collapsed ancestors and an active connector ID. Drilling into a dependency pushes the current connector onto the stack and sets the dependency as active. Clicking a collapsed row pops back to that point. The graph data is immutable — only the view state changes.

```typescript
private _drillInto(connectorId: string) {
  const current = this._findNode(this._activeConnectorId);
  if (current) {
    this._ancestorStack = [...this._ancestorStack, {
      connectorId: this._activeConnectorId,
      status: current.status, goals: current.goals,
      dependencies: current.dependencies,
    }];
    this._activeConnectorId = connectorId;
  }
}
```

Each collapsed row renders with dependency badges — small pills showing which sub-connectors are satisfied and which still need setup. The active panel renders a goal sidebar and content area, dispatching to `<setup-credential-form>`, `<setup-candidate-list>`, or `<setup-status>` based on the active goal's type.

## What It Unlocks

The dependency chain is no longer invisible. A user setting up Signal sees that it needs SMS capability, sees that Numbrrs provides it, drills in, enters credentials, and returns to Signal's setup — all without page navigation. The accordion collapses what's behind them into a single row with status badges, so they always know where they are in the chain.

The `returnTo` parameter now validates against the connector registry before storing — the review flagged it as a potential redirect vector. Small fix, the kind of thing that only surfaces when someone reads the code without the implementation context.
