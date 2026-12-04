---
title: Seven Fixes, One Physics Layer
date: 2026-12-04
entry_type: diary
subtype: note
projects:
  - casehubio/quarkmind
images:
  - images/morph-physics-update.svg
---

A Siege Tank enters Siege Mode. The `Unit` record faithfully updates its type to `SIEGE_TANK_SIEGED`. The `PhysicsUnit` — the object the physics engine actually moves — keeps the old type's speed. The tank that should be rooted to the ground keeps rolling forward for one tick before `computeIfAbsent` lazily creates a corrected entry.

One tick is nothing. Except when you're building a simulation that must match SC2 tick-for-tick.

The fix is three lines in three places inside `handleMorph()`: look up the `PhysicsUnit` by tag, call `updateType()`. Mode switches, tracker-driven morphs, and non-tracker morphs each needed it. But the real surprise was what the fix revealed: `SC2Data.UNIT_SPEEDS` had no entry for `SIEGE_TANK_SIEGED`, `LIBERATOR_AG`, or `WARP_PRISM_PHASING` — all the immobile mode-switch targets. They fell back to the 3.0 u/s default. A siege tank at speed 3.0 is not siege mode.

The companion fixes were smaller but cut from the same cloth. `StaticBody.waypoints()` allocated a fresh `ArrayDeque` on every call — 22 loops per tick, every building, every tick. Static bodies never move, so the deque is always empty and always discarded. A cached constant costs nothing. `enablePhysicsEngine()` captured `terrainGrid` at construction time, creating an implicit ordering dependency — if terrain was set after physics was enabled, the engine silently used stale terrain. Lazy construction on first tick solves it: the engine always sees the current terrain.

The cumulative deflection fix closes a gap from the steering spec: workers deflected by approach steering were never re-pathing. Each individual deflection was clamped to 0.5u, but over many loops a worker could drift several units from its planned route and keep following waypoints that now led through obstacles. Tracking cumulative displacement per worker and triggering an A* recompute at 0.5u total is cheap and correct.

The acceleration verification was satisfying in a different way. Per-loop SC2 recordings from #777 showed worker acceleration at 0.0096 u/loop² — matching `4.9 / 22.4² = 0.00977` exactly. The forage entry that said "acceleration scales by game-speed²" was right all along: the data editor's 2.5 times 1.96 gives 4.9, and the EM uses 4.9 directly in `speed += ACCELERATION × LOOP_DURATION`. No double-scaling, no mystery constant. Sometimes the fix is confirming that nothing is broken.
