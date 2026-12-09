---
layout: post
title: "The HashMap That Shuffled the NavMesh"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [navmesh, determinism, emulated-game, identityhashmap, debugging]
---

# The HashMap That Shuffled the NavMesh

Two identical EmulatedGame instances — same map, same seed, same workers — producing different mineral counts. The delta was always exactly 5. One mining trip, gained or lost depending on the run.

The self-baseline tests made it visible. Run an EM against itself: same code, same inputs, two instances. Most scenarios matched perfectly. A few didn't — and the divergence appeared at a different tick each time, always in multiples of 5.

## The Three-Run Pattern

Two instances diverging tells you something is non-deterministic. It doesn't tell you what kind. We ran three instances in parallel. Two would agree and the third wouldn't — but which two changed between runs. That rules out static leaks and JIT effects. The divergence source is object allocation order, which varies per JVM invocation.

The suspect list for allocation-dependent non-determinism is short: `IdentityHashMap`, `HashMap` keyed by objects without `hashCode()`, and `.values()` or `.keySet()` iteration on either. `System.identityHashCode()` determines bucket placement, and new objects get different identity hashes each time.

## One Line, Five Minerals

`NavMeshBuilder.build()` used an `IdentityHashMap<Tri, NavTriangle>` to map JTS triangulation results to `NavTriangle` objects during portal construction. The map was fine for that — point lookups don't care about iteration order. The problem was one line further down:

```java
allTriangles.addAll(triMap.values());
```

`triMap.values()` iterates in identity-hash order. Each `new EmulatedGame()` creates a fresh NavMesh with new `Tri` objects, so the triangle list came out in a different order each time. `SpatialIndex.locate()` returns the first matching triangle in a grid cell. A worker near a triangle boundary could get a different starting triangle — and from there, a slightly different A* path, a slightly different walk distance, and eventually one mining cycle phase-shifted by exactly one trip.

![How identity hash order propagates to mineral divergence](images/2026-12-09-identity-hash-propagation.svg)

The fix was equally one line — iterate the JTS triangulator's own `tris` list instead of the map's values:

```java
for (Tri tri : tris) {
    allTriangles.add(triMap.get(tri));
}
```

The `IdentityHashMap` stays — it's still the right tool for the O(1) adjacency lookups during portal wiring. We just stopped iterating it for collection.

## What Made It Hard to Find

The symptom — a 5-mineral divergence at an unpredictable tick — pointed at the mining loop, not at NavMesh construction. Walk distance, patch assignment, reroute timing: those are the systems that produce 5-mineral differences. NavMesh triangle ordering doesn't appear in any mining diagnostic. The connection runs through three layers of indirection: triangle list order → spatial index insertion order → `locate()` tie-breaking → pathfinding start triangle → walk distance.

The methodology that cracked it was incremental feature isolation. Run economy-only scenarios until the divergence appears. Then progressively simpler ones — fewer workers, fewer patches — until a minimal reproducer surfaces. The three-run pattern at each step tells you whether you've isolated it or whether the trigger is in something you removed. Once we had a scenario that diverged with a single worker on a single patch, the search space collapsed to movement and pathfinding.

## The Collection Ordering Rule

This one generalises. Any `HashMap` or `IdentityHashMap` whose iteration order feeds into simulation state is a determinism bug. We added a standing rule: never iterate `.values()`, `.keySet()`, or `.entrySet()` on identity-keyed maps when the order matters. Use the original source collection — the triangulator's list, the input array, whatever produced the keys in the first place.

Twenty-two self-baseline tests now pass with zero divergence across all scenarios.
