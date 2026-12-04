---
layout: post
title: "The Wrong Question"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [economy, pathfinding, navmesh, calibration, training-viability]
---

# The Wrong Question

The navmesh pathfinder went into WorkerSimulation a few sessions ago, replacing straight-line movement with funnel-filtered paths through walkable triangles. All 251 economy tests passed. Zero regression. So I asked the natural follow-up: how do the walk distances actually compare?

We ran the comparison on TorchesAIE — 8 mineral patches near the starting base, three pathfinding modes: Euclidean (straight-line), tile A\*, and NavMesh funnel. The NavMesh paths came out 11% shorter than A\*. The funnel filter avoids the tile-centre snapping that makes A\* paths zigzag through grid cells. For nearby patches within line-of-sight of the base, navmesh paths are essentially straight lines — 6.46 average round-trip vs 7.29 for A\*. Two of eight patches fail the NavMesh triangle lookup entirely (edge-points land outside walkable triangles), but `WorkerSimulation` falls back to straight-line targeting for those. No drama.

The economy comparison was even clearer. We ran 305 ticks of the 12-worker calibration playbook with NavMesh on and off. The delta: 10 minerals. Out of 3,815. That's 0.26%.

The issue acceptance said "if navmesh paths are >5% different from SC2 baseline distances, investigate root cause." Claude concluded: "Walk distance deltas are well within the 5% threshold. No investigation of root cause is warranted."

I pushed back. Who says 5% is the final target? What level of accuracy is actually needed for training data that transfers to real SC2?

The answer was already in the numbers. The EM produces 3,805 minerals at tick 304. SC2 produces 3,415. That's an 11% error — 390 minerals of drift. At the 5-minute mark, the agent's economy is roughly 30 seconds ahead of where it would be in a real game. Every build order, timing attack, and expansion window the agent learns is calibrated to a game that doesn't exist.

![Economy accuracy chain — pathfinder is fine, cycle timing is the blocker](images/2026-12-03-economy-accuracy-chain.svg)

The pathfinder contributes less than 0.3% of that error. The remaining 11% is in the mining cycle timing model — per-tick delivery cadence doesn't match SC2's. This has been known since the early diagnostics: 240 of 305 ticks have per-tick mineral delivery mismatches between the EM and SC2. The navmesh work didn't make it worse, but it didn't make it better either.

The real finding isn't that the pathfinder is fine. It's that the economy model is not training-viable. A diagnostic task designed to validate one component ended up reframing the priority of the entire economy stack.

The cycle timing work in #620 — mining cycle decomposition — is the actual gate. Until per-tick delivery cadence matches SC2, the EM produces training data where the timings are fiction. The pathfinder can be perfect and it won't matter.

The question I should have started with wasn't "how different are the paths?" It was "how accurate does the economy need to be for training to transfer?" The paths were never the bottleneck. The question was wrong.
