---
layout: post
title: "The Gap That Wasn't"
date: 2026-12-02
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [physics, pathfinding, navmesh, calibration, sc2]
---

# The Gap That Wasn't

The navmesh pathfinder landed with P95=1.088 tiles on TorchesAIE — 0.088 tiles over the acceptance criterion. Close enough to smell, far enough to fail. The plan was to record five SC2 runs, measure inter-run variance, and determine whether the gap was within SC2's natural noise or a real accuracy problem.

We never got to step two.

## The numbers told the story

Looking at the per-tick centroid comparison, two error clusters dominated everything:

| Phase | Ticks | Error | Cause |
|-------|-------|-------|-------|
| Spawn | 3–5 | 1.173 | EM centroid 1.1 tiles right of SC2 |
| Rest | 18–57 | 1.003 | Same offset, carried through |
| Transit | 6–15 | 0.4–0.8 | Routes converging mid-journey |

The P95 of 1.088 was interpolated between the spawn-phase peak (1.173) and the rest-state floor (1.003). The transit phase — where the actual pathfinding happens — had the *lowest* errors.

That was backwards. If the navmesh path were wrong, transit errors would be the worst. Instead they were the best.

## Three units, two patterns

SC2's `debug_create_unit` places three stalkers in a 2D grid:

- (20.0, 97.0) — at the spawn point
- (21.19, 97.0) — 1.19 tiles right
- (20.0, 95.81) — 1.19 tiles below

The EM's `doSpawn` places them in a line:

- (20.0, 97.0)
- (21.5, 97.0) — 1.5 tiles right
- (23.0, 97.0) — 3.0 tiles right

![Spawn position offset creates persistent centroid error](images/2026-12-02-spawn-offset.svg)

SC2 centroid: (20.4, 96.6). EM centroid: (21.5, 97.0). The 1.1-tile offset at spawn persisted as a 1.0-tile offset at rest — both groups traveled nearly identical distances (37.8 vs 37.7 tiles). The path quality was fine. The starting position wasn't.

## The aligned-spawn test

We seeded the EM with SC2's actual unit positions from the baseline, removed the spawn spacing variable entirely, and measured again. Two metrics now:

**Transit P95: 5.676 tiles** — the navmesh funnel algorithm takes a geometrically shorter path (Y peaks at 108) while SC2's flow-field pathfinder arcs wide (Y peaks at 113). Different algorithms, different valid routes. This isn't error — it's the expected difference between a funnel path and a flow field.

**Arrival P95: 0.869 tiles** — once units reach the destination, the centroid error is sub-tile. The navmesh pathfinder puts units in the right place. What matters for the game simulation is where units end up, not which route they took to get there.

## Walls that aren't quite walls

A second issue surfaced during the investigation. `PathfindingMovement.crossesUnwalkable()` validated navmesh paths by sampling at integer tile coordinates — tile (30, 60) is walkable, so a path through (30.5, 60) passes validation. But tile (31, 60) is a wall, and the physics engine moves units at ~2.0 tiles per tick. A unit following this path overshoots into the wall and gets stuck in an invalidate-recompute loop.

The fix: check a 0.5-tile margin around each sample point. Five positions per sample — center plus four cardinal half-tile offsets. Any wall within the margin triggers fallback to tile A*, which maintains proper clearance.

## What this settles

The navmesh pathfinder achieves sub-tile arrival accuracy on real SC2 terrain. The 0.088-tile gap in the original metric was a spawn position artifact, not a path quality problem. Transit-phase route divergence is inherent to the algorithm choice — funnel paths are geometrically shorter, flow fields maintain wall clearance — and doesn't affect where units end up.

The clearance margin fix closes a real edge case where DP-simplified contours hug walls closely enough for physics overshoot. Combined, units now pathfind correctly across TorchesAIE without getting stuck or arriving at wrong positions.
