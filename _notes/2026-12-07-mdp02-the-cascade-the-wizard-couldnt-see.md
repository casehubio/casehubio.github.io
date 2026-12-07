---
layout: post
title: "The Cascade the Wizard Couldn't See"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [setup-wizard, cascade, lit, goal-graph]
series: issue-410-setup-wizard-cascade
---

# The Cascade the Wizard Couldn't See

The setup wizard had a blind spot. Change a credential and every downstream goal dot stays green until the browser does a full re-fetch, parses the response, and re-renders. For a sub-second connectivity check, that's fine. For a Signal registration that takes thirty seconds of rollback, the user stares at a stale "satisfied" dot next to a spinner and wonders whether something broke.

The underlying problem is that the wizard treats each credential POST as an isolated operation. It submits, waits, then re-fetches the entire goal graph. No awareness of which goals are downstream. No awareness of whether a credential change invalidates the connectivity check or requires re-running the setup playbook.

## Edge metadata from the goal chain

The desiredstate runtime now models typed edges between goals — `ImpactKind` with three values: `NONE` (value passed through, no re-evaluation needed), `CHECK` (downstream may still be valid, re-check), and `DESTRUCTIVE` (downstream is definitely invalid, rollback may be needed).

The setup wizard's goal chain is a sequence of UI-level nodes: `capability:signal-number` → `credentials:signal` → `connectivity:signal` → `setup:signal` → `ready:signal`. These are the nodes the browser renders as sidebar dots. Each transition has a natural impact type — changing credentials is `DESTRUCTIVE` to connectivity (the old connection parameters are gone), while connectivity changes are `CHECK` for setup (might still be valid).

`SetupStatusResult` now carries an `edges` field — a flat list of `SetupEdge(from, to, impact)` records. The server builds these from adjacent GoalNode pairs:

```java
private static List<SetupEdge> buildEdges(List<GoalNode> goals) {
    if (goals.size() < 2) return List.of();
    var edges = new ArrayList<SetupEdge>();
    for (int i = 0; i < goals.size() - 1; i++) {
        edges.add(new SetupEdge(
            goals.get(i).id(), goals.get(i + 1).id(),
            edgeImpact(goals.get(i).id())));
    }
    return List.copyOf(edges);
}
```

## The namespace mismatch

The design spec assumed edges would come directly from the `ResolvedGoalGraph` — the desiredstate runtime's graph with edges between actual goal definitions like `signal-cli-installed` → `signal-cli-running`. That would have been elegant, but those names don't match the UI node IDs.

![Why UI-chain edges, not ResolvedGoalGraph edges](images/cascade-edge-namespace.svg)

The resolved graph operates on goal names (`signal-cli-installed`, `signal-cli-running`). The UI operates on composite IDs (`capability:signal-number`, `credentials:signal`). The browser needs edges it can match against the goals it renders. Building edges from the UI chain gives that directly — no mapping layer, no ambiguity.

## Browser-side BFS

On each graph load, the browser builds an adjacency map from the edges array. When the user submits credentials, the cascade classifier walks outward from the changed goal via BFS:

```typescript
private _classifyCascade(changedGoalId: string) {
    const affected: { goalId: string; impact: string }[] = [];
    let worstImpact = 'NONE';
    const queue = [changedGoalId];
    const visited = new Set<string>();
    while (queue.length > 0) {
        const current = queue.shift()!;
        if (visited.has(current)) continue;
        visited.add(current);
        for (const edge of (this._adjacencyMap.get(current) ?? [])) {
            affected.push({ goalId: edge.to, impact: edge.impact });
            if (edge.impact === 'DESTRUCTIVE') worstImpact = 'DESTRUCTIVE';
            queue.push(edge.to);
        }
    }
    return { affected, worstImpact };
}
```

Before the POST even fires, the browser updates downstream goal dots to transient visual states: grey pulsing for `re-validating` (NONE edges), amber for `re-checking` (CHECK), red pulse for `invalidated` (DESTRUCTIVE). The user sees instant feedback — "yes, the system knows those downstream goals are affected."

![Hybrid cascade flow](images/cascade-hybrid-flow.svg)

When the POST response arrives, `_reconcile` replaces the entire graph with the server's settled statuses. No corrective re-fetch needed — the response already contains the full graph. One round trip.

## Single round trip

The credential endpoints — `submit-credentials-for`, `clear-credentials`, and `delete-credential` — all return the full `SetupStatusResult` now. The browser's old two-step pattern (POST then GET) collapses to a single POST with reconciliation. The cascade display fills the gap between "user clicked Save" and "server responded" with meaningful visual state rather than a generic spinner.

The transient states are browser-only. The server never sends `re-validating` or `invalidated` — it always returns settled statuses (`satisfied`, `active`, `pending`, `blocked`). If the browser's prediction was wrong, reconciliation silently corrects it. The common case is that the prediction is right and the dots simply settle into place.
