---
layout: post
title: "One Physics Loop to Rule Them All"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [physics, emulation, sc2, architecture]
series: issue-629-full-unit-physics-sim
---

# One Physics Loop to Rule Them All

SC2 runs one physics simulation for every unit on the map. Workers, Marines, Ultralisks — they all step through the same per-loop pipeline: accelerate, move, collide, repeat. Twenty-two times per game tick, every unit participates in the same collision space.

The EmulatedGame had two separate systems. Workers got the full treatment — per-loop kinematic movement with acceleration, flow-field steering, pairwise collision. Two hundred issues of calibration work went into making worker mineral delivery match SC2 tick-for-tick. Army units got something else entirely: one step per tick, constant speed, no acceleration, no unit-unit collision. A Marine walking through a mineral line passed through workers like a ghost.

![Before and after — two movement systems become one](images/physics-before-after.svg)

The gap was clear. The fix was not.

## The calibration trap

The obvious approach — extract a `PhysicsEngine` and have everything use it — runs straight into 200+ issues of worker calibration. Worker physics is calibrated against dual-run SC2 baselines. Every constant (acceleration 4.9 u/s², arrival threshold 0.17 tiles, collision radius 0.75) was measured from real SC2 recordings. Touching any of it risks regression.

I decided on full delegation — the PhysicsEngine would own movement, acceleration, collision, and steering for all entity types. WorkerSimulation becomes a pure state machine. The safety net: dual-run calibration baselines already exist, recorded from controlled SC2 sessions. If the refactored code produces different results, the baselines catch it immediately.

But full delegation in one shot would be reckless. Three phases, each gated by calibration:

1. **Army kinematic movement** — army units gain acceleration, per-unit-type speeds, and collision. Workers unchanged. All existing baselines must pass.
2. **Cross-entity collision** — buildings and workers enter the collision space. Army units can't walk through mineral lines or overlap buildings.
3. **Worker movement extraction** — WorkerSimulation delegates movement to PhysicsEngine, keeping only the state machine.

## PhysicsBody — one interface for everything

The engine needs to treat workers, army units, and buildings uniformly. `PhysicsBody` is the abstraction:

```java
public interface PhysicsBody {
    Point2d position();
    void setPosition(Point2d position);
    double collisionRadius();
    double maxSpeed();
    double acceleration();
    // ...
    boolean isStatic();
}
```

Three implementations: `SimulatedWorker` (already mutable — natural fit), `PhysicsUnit` (mutable adapter for immutable `Unit` records), and `StaticBody` (buildings — collision target only, no-op movement). The engine doesn't know what it's moving. It just reads speed, applies acceleration, resolves collisions.

The interesting constraint: `Unit` is an immutable record. Every tick, army unit positions are reconstructed as new `Unit` instances from `PhysicsUnit` state. `PhysicsUnit` persists across ticks to maintain kinematic state — without persistence, a Marine would re-accelerate from rest every tick, moving at ~65% of its correct speed.

## Per-unit-type speeds from SC2Data

Army units previously shared a single hardcoded `unitSpeed = 0.5`. SC2Data already had 28 unit speeds (Zealot 3.15, Stalker 4.13, Ultralisk 4.13 tiles/sec), but nothing consumed them for movement. `PhysicsUnit` reads speed directly from SC2Data per unit type.

Collision radii were new — 17 entries from the SC2 data editor, ranging from 0.375 (Marine, Zergling) to 1.0 (Ultralisk). These feed the CollisionGrid for spatial partitioning.

## Buildings and workers in the collision space

Phase 2 put buildings and workers into the same body list as army units. Buildings enter as `StaticBody` with circumradius collision — for a 3×3 Gateway, the collision radius is √(1.5² + 1.5²) ≈ 2.12 tiles. The circumradius is intentionally larger than the inscribed rectangle: proportional pushback activates before a unit can reach the footprint cells, keeping the existing `enforceWall()` as a hard backstop that rarely fires.

Workers entered as read-only `StaticBody` instances at their current positions. Army units collide with mineral lines. Workers themselves still moved via WorkerSimulation — the engine pushed army units around workers without disturbing the calibrated economy.

## The extraction

Phase 3 was the real test. `SimulatedWorker implements PhysicsBody` — 16 interface methods mapping directly to existing fields. `position()` returns `position`. `maxSpeed()` returns `MAX_SPEED`. No adapter, no wrapper, no indirection. The mutable worker was already a physics body waiting to be named.

The state machine methods — `stepOneMineralLoop`, `stepOneGasLoop`, `stepOneMuleLoop` — each had `w.moveOneLoop()` calls scattered through them. Six call sites. Each one replaced with a flag check: when the physics engine handles movement, skip the inline `moveOneLoop()` and let the engine's kinematic step do the work. The state machine still checks `isAtTarget()` for arrivals and runs the same micro-state pump (mining → cargo pickup → return → deposit → next patch). It just doesn't move anything.

The hard-collision clamp in `applyApproachSteering()` — the per-worker minimum-separation enforcement — was gated by the same flag. When the physics engine is active, its proportional pushback handles all collision pairs including worker-worker. Keeping both would cause double-pushback and systematic over-separation.

The tick sequence collapsed from three separate movement calls to one:

```
unifiedPhysicsTick():
    allBodies = workers + army + buildings
    compositeCallback = workerStateMachine + armyWaypoints
    physicsEngine.stepAllLoops(allBodies, 22, callback)
```

Workers, friendly army, enemy army, and buildings — all in one `stepAllLoops()` call. The composite callback chains the worker state machine (including approach steering) and the army waypoint manager, both firing after each loop's movement step.

## What fell out of the review

The code review caught a Blink bug: `executeBlink()` always looked up `friendlyPhysicsUnits`, even when processing an enemy blink. Enemy blinks silently skipped the position sync, and the next tick's writeback reverted the teleport. One-line fix — resolve the map from the `state` parameter.

It also flagged 97 lines of dead code. Phase 2's intermediate `moveArmyWithPhysics()` — the army-only physics path — was superseded by Phase 3's unified tick. The old method was unreachable but still present. Deleted.

Morph sync gaps remain: when a unit changes type (Siege Tank to Siege Mode, Zergling to Baneling), the `PhysicsUnit` retains stale speed and collision radius from the old type. `updateType()` exists but isn't called from any morph path. Tracked for a follow-up.

## What it means

The EmulatedGame now has the same physics architecture as SC2. One per-loop simulation for everything. Workers accelerate, army units accelerate, they all collide in the same grid, and the engine doesn't know the difference. WorkerSimulation is a pure state machine that reacts to positions the engine provides. The 200-issue calibration investment survived intact — 52 dual-run baselines pass with zero regression.

The remaining gap is calibration, not architecture. Army unit positions haven't been validated against SC2 replay ground truth yet. The engine moves them with the right acceleration model and the right per-unit speeds, but whether a Stalker ends up in the same position as SC2's Stalker after 50 ticks — that needs measurement. The infrastructure is there. The physics is there. The tuning comes next.
