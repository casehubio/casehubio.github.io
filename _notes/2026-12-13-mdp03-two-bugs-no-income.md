---
layout: post
title: "Two Bugs, No Income"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [physics-engine, mining, collision, debugging]
---

# Two Bugs, No Income

The unified physics engine has been in the codebase since late November. It moves army units, resolves collisions, handles waypoints. Workers implement the same `PhysicsBody` interface. But on the `%emulated` profile — the production path — workers reach their mineral patches and never mine. Zero income in 300 ticks. Every accuracy number in the physics doc comes from tests that bypass the engine entirely.

The symptom pointed to one bug. The fix required two.

## The Null Target

The physics engine and the worker simulation disagree about what "arrived" means.

`SimulatedWorker.moveOneLoop()` moves the worker toward its target, and when it gets there, returns `true`. The target stays set — `isAtTarget()` checks `position.distanceTo(targetPosition) <= threshold`, and both position and target point to the dock. The state machine sees the arrival and starts mining.

`PhysicsEngine.moveOneLoop()` does the same movement, but on arrival it calls `setTarget(null)`. This is correct for the physics engine — it signals "nothing left to move toward." But `isAtTarget()` checks `targetPosition != null` first. Null target means false. The worker is physically at the dock, but the state machine never sees it arrive.

![The arrival gap between PhysicsEngine and WorkerSimulation](images/2026-12-13-physics-engine-arrival-gap.svg)

The fix is seven lines at the top of `stepOneLoop` — the per-loop callback that runs after the physics engine moves bodies. If `targetPosition` is null, restore it to the worker's current position. Now `isAtTarget()` returns true (distance is zero), `isAtFinalTarget()` returns true (no waypoints remain), and all the downstream state transitions fire correctly.

## The Collision Wall

With the target fix applied, some workers mined — briefly. The diagnostic showed 8 mining at tick 2, then all 12 stuck in `RETURNING_MINERALS` by tick 8. Position frozen at (10.20, 10.76). Speed 2.625 — non-zero, still trying to move. Target at (9.79, 10.25) — the deposit point. Distance 0.65u. Never closing.

The deposit point is 2.87u from the Nexus centre. The Nexus circumradius — `sqrt(2.5² + 2.5²)` — is 3.54u. The deposit is inside the building's collision zone. Every loop, the physics engine moved the worker toward the deposit, and then the collision resolver pushed it back out.

![Why workers can't deposit: the circumradius exceeds the deposit distance](images/2026-12-13-collision-prevents-deposit.svg)

The physics doc already said it: "Mining workers do NOT collide with other workers. Workers walk through each other." But the physics engine doesn't know that — it resolves collisions between all `PhysicsBody` pairs, including workers against buildings.

The fix: `SimulatedWorker.collisionRadius()` returns 0, and `CollisionGrid.rebuild` skips bodies with radius ≤ 0. Workers use the NavMesh pathfinder for obstacle avoidance, not the collision resolver — the two systems serve different purposes.

## The Spawn Offset

A third bug surfaced from the HANDOFF: initial workers spawned 5.6u from the Nexus instead of 2.9u. `EmulatedGame.reset()` computed `workerRallySpawnPos()` and passed the result to `WorkerSimulation.onInitialWorkers()`, which called `rallySpawnPos()` again. Double offset. Same thing in `injectWorkerForPinnedCalibration()` and `injectWorkerAtBase()`. The fix: pass the base centre and let WorkerSimulation apply the offset once.

## Silent Baselines

The accuracy baseline test swallowed every exception — `catch (Exception e) { /* skip failed replays */ }`. When Zerg larvae were added in #712 (3 extra units at game start), all 88 Zerg runs started throwing on the initial state match and silently vanished. The run count dropped from 236 to 148 to 130, and the report kept showing 100% accuracy on fewer and fewer games.

The fix excludes `LARVA` from the initial unit count comparison (they're transient and not consistently represented in tracker events), counts and categorises every exception instead of swallowing them, and asserts that zero runs were skipped.

## What This Changes

The physics engine path now mines. Income rate is lower than the non-physics path — roughly 170 vs 219 minerals in 20 ticks — because the physics engine uses a different deceleration model and doesn't apply the fixed-point direction decomposition that was calibrated for the non-physics path. That's calibration work, not a bug, and it lives in the queue behind the walk-distance baselines.

The accuracy baseline, when it next runs with the oracle replays, will process 88 more Zerg games and report any that still fail instead of hiding them. Eighteen NavMesh triangulation failures and the SCV loss trace remain — both need the replay data to reproduce.
