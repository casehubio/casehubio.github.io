---
layout: post
title: "The Probe That Walked Like a Zealot"
date: 2026-12-19
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, fixed-point, tdd, calibration]
series: issue-876-phase-offset-switch-rate
---

# The Probe That Walked Like a Zealot

The emulator's 1-worker cycle matched SC2 at 105 loops. The dock animation matched at 46. Post-pickup matched at 8. Walk step count matched at 25. Everything agreed — until I looked at the per-loop walk deltas, where 24 of 25 steps were wrong.

The deltas are the per-loop position changes in SC2's 20.12 fixed-point units. Step 0 matched perfectly: `(6, -78)`. Every step after that drifted — the EM's Y component was consistently 1-4 fp larger than SC2's, growing with speed.

Three things could cause this: the starting position (computed by `depositEdgePoint` in `double`), the dock target (computed by `rectEdgePoint` in `double`), or something in the direction computation itself. Claude ran simulations with SC2's exact positions and all three candidate targets — patch centre, SC2 dock, and the EM's current edge point. The result was the same: 24 mismatches regardless of target. The direction is dominated by the large Y distance (the patch is 6u below the base), so target Y differences of 87 fp barely change the direction vector.

That ruled out the target as the primary cause. The problem was upstream.

## The speed profile told the story

I extracted every walk cycle from `debug-create-1w-run1.json` — five complete cycles, each with 52 steps (26 per leg). The speed profiles were identical across all five:

![SC2 speed profile vs EM old MAX_SPEED](images/2026-12-19-speed-profile.svg)

SC2 showed a clean triangle: 16 acceleration steps rising to a peak magnitude of 630 fp, then 10 deceleration steps back down. The EM showed a trapezoid: 12 acceleration steps, a flat plateau at 573 fp, then deceleration. The plateau was the speed cap — `MAX_SPEED_FP = fromString("3.15") = 12902`.

The probe's speed in `SC2Data.unitSpeed(PROBE)` was 3.94 u/s. The fixed-point constant was hardcoded to 3.15 — the zealot speed. A copy-paste bug. The probe had been walking at zealot pace through every simulation.

## The TDD gap that let it happen

The 105-loop cycle had been matching because the wrong max speed happened to produce the right total. A lower speed cap meant the walker spent more loops at max speed (the flat plateau), and the total distance covered in 25 steps still matched. It was a compensation constant in disguise — one error cancelling another.

This is exactly the pattern the physics doc warns about. And we had no test that could catch it, because no test checked the *shape* of the speed profile, only the total cycle time.

The fix was to derive `MAX_SPEED_FP` from `SC2Data.unitSpeed(PROBE)` instead of hardcoding it. The cycle time immediately broke — 105 dropped to 103 — confirming the compensation. The deceleration trigger now fires differently with the correct speed, and fixing that is the next problem.

## Proving constants, not assuming them

The MAX_SPEED discovery forced a broader question: which other constants are wrong? I audited every physics constant in the EM against its evidence. The result was uncomfortable. `ARRIVAL_OUTLINE_RADIUS = 0.375` traces to the SC2 API. `ACCEL_STEP_FP = 895` is computed from SC2 data values. But `WORKER_DEPOSIT_RADIUS = 0.374` was measured from one heading with a range of [0.354, 0.408]. `NEXUS_CHAMFER = 1.5` was a best fit with 0.017u residual. Neither is exact.

The approach going forward: every constant gets a TDD test that proves it from SC2 recording data, with a Javadoc documenting its source and confidence. No more "HIGH confidence" labels that mean "probably right." Either a test proves it from SC2 data, or it's explicitly marked as undetermined.

Five tests are in now — acceleration step, max speed bound, deceleration symmetry, dock boundary, and deposit boundary. Nine constants remain to be verified to exact SC2 fixed-point precision. Some just need the SC2 source data confirmed. Others need new recordings at different approach angles.

The 1-worker cycle will match SC2 again when every constant in the chain is proven, not fitted.

## Session 4: the constants were right all along

All nine constants are now proven to exact fixed-point precision. Each has a TDD test that derives the value from its SC2 source, verifies every intermediate truncation in the fixed-point chain, and asserts the EM constant matches. PATCH_HW through NEXUS_CHAMFER — nine tests, nine passes.

The cycle is still 103.

Which means the constants were never the problem. The deceleration trigger fires at the same step in both engines. The speed profile is symmetric. The fixed-point arithmetic is identical. The 2-loop gap is somewhere else entirely.

## The probe that didn't stop

I found it by looking at the dock position in SC2's recording. The Minkowski boundary of a 2×1 patch grown by the probe radius sits at 43.375 from the patch centre. The EM's dock position matches exactly: 43.375. SC2's dock position is 43.354. That's 87 fp inside the boundary — the probe overshot it.

SC2 doesn't snap to the target on the final movement step. It takes the full deceleration step, even when that step exceeds the remaining distance. The last step is 225 fp and the remaining distance is 139 fp, so the probe moves 86 fp past the boundary and docks there. Five cycles, all identical — not random, not drift. The overshoot is deterministic.

The EM snaps: `if (stepFp >= distFp) { position = targetPosition; }`. Every game-engine tutorial teaches this. It's the obvious, robust approach. And it's wrong for this engine.

The snap shortens each walk by 87 fp. At the final deceleration speed, 87 fp is roughly 1 loop of travel. Two walks per cycle, two snaps, two missing loops. 105 drops to 103.

The fix is conceptually simple — take the full step instead of snapping. But the overshoot amount depends on the speed at arrival, which depends on the deceleration profile. Applying the fix with the current deceleration produces 102, not 105. The probe overshoots too far because the EM's step size on the final loop is larger than SC2's. The step sizes drift because direction decomposition in fixed-point doesn't preserve vector magnitude exactly, and the error accumulates differently when the target position is 87 fp off.

This is the kind of problem where fixing one thing doesn't help until you fix everything. The constants, the deceleration, the target position, and the arrival logic all couple through the fixed-point truncation chain. The session proved the constants are right. The next session gets to find out what isn't.
