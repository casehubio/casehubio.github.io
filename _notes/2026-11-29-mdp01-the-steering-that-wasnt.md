---
title: "The Steering That Wasn't"
date: 2026-11-29
author: Mark Proctor
entry_type: note
subtype: diary
projects:
  - casehubio/quarkmind
tags: [sc2, emulated-game, worker-physics, pathfinding, steering]
refs:
  - "#769"
  - "#772"
  - "#768"
---

# The Steering That Wasn't

SC2 workers take longer paths at higher saturations. The per-loop profiler (#772) proved it — at 3 workers per patch, approach walks are +1.51u longer than baseline. The acceleration is identical at every saturation level. It's purely a distance effect: workers route around occupied patches on approach, adding path length without slowing down.

The question was: what mechanism does SC2 use to create these path extensions?

## The Flow-Field Myth

I'd been calling it "flow-field pathfinding" since the issue was filed. The term came from student research pages that attributed flow fields to StarCraft 2. It seemed plausible — flow fields are a natural fit for steering units around dynamic obstacles.

But when I went looking for the primary source, the evidence fell apart. The student pages had confused StarCraft 2 with Supreme Commander 2 — both abbreviated "SC2" in their references. Supreme Commander 2 uses flow fields. StarCraft 2 does not.

James Anhalt's GDC 2011 talk — "AI Navigation: It's Not a Solved Problem, Yet" — describes the actual system: a constrained Delaunay triangulation navmesh for global paths, A* with a funnel filter for routing, and local steering behaviors (separation, avoidance, flocking) for collision avoidance. No flow fields anywhere.

The walk extensions our profiler measures come from the steering layer — workers deflected around occupied patches by local avoidance forces, not by a precomputed direction field.

## Three Mechanisms, All Wrong

The EM had accumulated three overlapping mechanisms trying to model this effect:

1. **Lateral dodge** (`resolveAllMineralCollisions`) — pushed workers perpendicular to their heading on physical collision. Wrong: SC2 extends walk *distance* by routing, not by displacement. A pushed worker arrives at the same endpoint via the same straight line — only its position jitters.

2. **Empirical detour** (`insertApproachDetour`) — injected a midpoint waypoint calibrated to the profiler magnitudes. Right numbers, wrong model: the waypoint was fixed at the path midpoint regardless of where the actual miners were standing. Dead code — the flag was `false`.

3. **Speed factor** (`COLLISION_SPEED_FACTOR`) — slowed workers on contact. Already disabled (set to 1.0). SC2 profiler confirmed acceleration is constant at all saturations.

Three mechanisms, zero correct ones.

[![Steering vs Dodge comparison](images/steering-vs-dodge.svg)](images/steering-vs-dodge.svg)

## Per-Loop Steering

The replacement is a single method — `applyApproachSteering()` — that runs once per game loop after all workers have moved. The model:

1. Workers approaching a mineral patch (`MINING_MINERALS` task, not yet arrived) get deflected by repulsive forces from nearby miners and waiters at patches.
2. The force is projected onto the perpendicular of the worker's heading — it curves the path without changing speed.
3. The force constant is saturation-aware: `K_eff = K_base × empiricalShape(w/p)`, where `empiricalShape()` is the piecewise-linear curve from the SC2 profiler data. This handles the nonlinear shape — the peak at 3 w/p and the 69% drop at 4.5 w/p.
4. Sources within 0.5u are de-duplicated per patch (a miner and three waiters stacked at the same patch face shouldn't produce 4× the force).
5. Positions are snapshotted before computing deflections, then batch-written — order-independent.

The interaction radius is R=6.0u — the full approach walk distance. Workers start being steered from the moment they leave the town hall, not just in the last 2u near the patch. This was a calibration discovery: at R=2.0u, the steering window was too short (5-10 loops) to accumulate measurable path extension. Only when R covered the entire mineral line did the economy impact appear.

## The Calibration Wall

The first implementation produced zero measurable effect. Literally zero — identical mineral totals with and without steering at every saturation level. I spent time debugging: were the repulsion sources being collected? (Yes — 8 sources at steady state.) Were approaching workers being filtered correctly? (Yes — 2-5 workers per loop.) Was the force non-zero? (Yes.)

The problem was geometric. Per-loop lateral displacement of ~0.02u doesn't add path length in a measurable way. The worker takes a slightly curved route from A to B, but A and B don't change — the straight-line distance between start and end is the same. The path is longer, but the endpoint distance the phase listener measures isn't.

The fix was increasing R from 2.0 to 6.0 and K_base from 0.15 to 1.5. With the full approach walk inside the interaction radius, the steering accumulated enough deflection across 30+ loops to curve the path measurably. The economy impact at the calibrated values:

| w/p | Income delta |
|-----|-------------|
| 1.0 | 0% |
| 1.5 | -0.6% |
| 2.0 | -2.8% |
| 3.0 | **-8.6%** |
| 4.5 | -4.7% |

The shape matches the SC2 profiler: negligible at low saturation, peak at 3 w/p, dropping at 4.5 w/p where most workers are waiting rather than walking.

## What Changed

The old collision model (90 lines) is gone. The empirical detour (20 lines, dead code) is gone. Three configuration fields removed (`LOW_SATURATION_DODGE_SCALE`, `HIGH_SATURATION_DODGE_SCALE`, `COLLISION_ENABLED`). Two new configurable constants added (`steeringForceConstant`, `steeringInteractionRadius`).

The A* pre-routing via `markActiveMinersAsObstacles()` stays — it matches SC2's two-layer architecture. Global routing plans around obstacles. Local steering adjusts in real time. Without pre-routing, workers charge directly at miners before swerving — visually wrong and architecturally backwards.

One known gap remains: return-leg walk distance at 4.5 w/p is ~11% short. SC2 shows +0.37u from walker-vs-walker avoidance on the return leg. The steering model only deflects approach walks — return walks are straight lines. That's a separate issue if it matters enough to fix.
