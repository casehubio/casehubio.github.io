---
layout: post
title: "The Factory That Forgot It Was Shared"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [topology, coordination, concurrency, refactoring]
---

# The Factory That Forgot It Was Shared

Every `CoordinationTopology` in agency had the same structural defect: `configure()` wrote per-case mutable state — loops, cascade handlers, budget pools, bridged role maps — into instance fields. Call it once, everything works. Call it twice from two cases on the same topology instance, and the second silently overwrites the first.

The topology was already a factory. It just didn't know it was shared.

## The shape of the problem

Seven topology implementations, all with the same pattern. `CentralisedTopology` was the clearest example — `configure()` stored three `AgentDecisionLoop` instances and a `CascadeHandler` as instance fields. `HiveTopology` was worse: `groupId`, `tenancyId`, `bridgingPolicy`, `patternType`, and an entire `ConcurrentHashMap<String, BridgedRoleState>` all lived on the shared instance. Any method that touched these fields — `onSwarmEvent()`, `onFeedback()`, `onDegradation()` — was operating on whatever case happened to `configure()` last.

The interface reinforced this by putting the per-case callbacks on the topology itself:

```java
public interface CoordinationTopology {
    CoordinationPlan configure(TopologyContext context);
    void onFeedback(CoordinationFeedback feedback);  // whose feedback?
    void onDegradation(DegradedEvent event);          // whose event?
}
```

There was no place for a second case's state to live.

## The fix

Two new interfaces: `TopologyRuntime` owns the per-case callbacks and wraps the `CoordinationPlan`. `SwarmAwareRuntime` extends it with `onSwarmEvent()`. The topology interface simplifies to `describeTopology()` and `configure()` — a true factory.

![Before and after: topology state extraction](images/topology-runtime-before-after.svg)

`SwarmAwareTopology` uses a covariant return type so callers who hold a swarm-aware topology get `SwarmAwareRuntime` back from `configure()` without casting — a pattern I should have used from the start.

Each topology gets an inner runtime class that holds what were previously instance fields. `CentralisedRuntime` owns the loops and cascade handler. `HiveRuntime` owns the bridged states, pattern type, group and tenancy identifiers. `HierarchicalRuntime` owns the collapsed-loop set that degradation modifies. The topology constructor keeps only the immutable configuration — strategies, policies, agent roles.

## GraduationState needed a factory too

The code review caught something I'd missed: `GraduatedTopology` took a `GraduationState` at construction and passed the same instance into every runtime. Two cases would share graduation scopes — feedback from one would change the other's scope progression. The fix was straightforward: accept a `Supplier<GraduationState>` so each `configure()` creates a fresh state. A convenience constructor preserves backward compatibility for the single-case path.

## What's left incomplete

`MultiSwarmTopology` has the most per-case state — ten concurrent maps tracking beliefs, progress, resource claims, notifications, and completed members — but it also implements `RegistryListener`, and the registry callbacks mutate the same maps. Moving everything to the runtime requires deciding how registry events are routed to multiple active runtimes, which is a genuinely different problem. The current extraction is a thin delegate; the deeper isolation is tracked separately.

The token recorder wiring on `CentralisedTopology` is another pre-existing issue: `wireTokenRecorder()` sets a recorder on the shared routing strategy, so a second `configure()` overwrites the first's accounting. That needs per-runtime strategy wrapping, but it existed before this change and belongs in its own fix.
