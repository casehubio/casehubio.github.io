---
layout: post
title: "Measuring the Detour"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, steering, walk-distance, calibration, instrumentation]
---

# Measuring the Detour

The steering model has been producing the right economy impact curve for weeks — income drops 8.6% at 3 workers per patch, recovers to -4.7% at 4.5. Qualitatively correct. But we had no way to check whether workers were actually walking the right distances, or whether the economy numbers were right for the wrong reasons.

SC2 profiler data from real recordings gives per-loop walk-to-patch distances at five saturation levels. The numbers are remarkably tight: 2.92 units at 1.0 w/p, rising to 4.43 at 3.0, then dropping back to 3.39 at extreme oversaturation. SC2 workers barely increase their walk distance even when every patch is contested. They jostle, adjust laterally, queue — but they don't walk far.

The EM had no per-loop position tracking. `WorkerPhaseListener` records phase transitions at tick boundaries — enough to measure cycle durations, not path lengths. To measure actual walk distances, we needed something at game-loop granularity.

## Three accumulation points

The instrumentation adds a `walkToPatchAccum` field to each worker, reset when a walk-to-patch trip begins. Distance accumulates from three sources within each game loop:

1. **Forward movement** — `moveOneLoop()` advances the worker toward its target. The distance moved is captured before and after.
2. **Steering displacement** — `applyApproachSteering()` laterally deflects workers around occupied patches. The displacement magnitude was already computed; now it also feeds the accumulator.
3. **Collision push** — the hard-collision clamp pushes overlapping workers apart. Small per-loop contribution, but it adds up.

When the walk-to-patch phase ends — the worker starts mining or enters the waiting queue — a new callback fires with the accumulated distance. The existing `WorkerPhaseListener` interface gained one default method. Zero breaking changes, zero cost when no listener is set.

## What the numbers said

![Walk distance divergence](images/2026-12-05-walk-distance-divergence.svg)

| w/p | SC2 (u) | EM (u) | Delta |
|-----|---------|--------|-------|
| 1.0 | 2.92 | 3.44 | +18% |
| 1.5 | 2.99 | 4.47 | +50% |
| 2.0 | 3.48 | 6.89 | +98% |
| 3.0 | 4.43 | 28.83 | +550% |
| 4.5 | 3.39 | 40.44 | +1093% |

At 1.0 workers per patch — where steering is completely inactive — the EM already walks 18% too far. Pure geometry. The mining target edge-point calculation or the A* path is placing workers slightly too far from their patches.

At 1.5 to 2.0, steering kicks in and the gap widens. The force constant K and interaction radius R push workers laterally more than SC2 does. This is the range where tuning those constants should close the gap.

At 3.0 and above, something breaks. Workers walk 28 to 40 units instead of 3 to 4. An order of magnitude. This isn't a force-constant problem — it's a reroute cascade. When cumulative lateral deflection exceeds 0.5, the worker repaths via A*. At high saturation, every new path runs through more steering interactions, which triggers more deflection, which triggers another repath. Workers spiral through repeated detours that SC2 workers never take.

The SC2 data makes this even more interesting: walk distance *decreases* at 4.5 w/p compared to 3.0. Workers at extreme oversaturation are grabbing the nearest available patch opportunistically rather than walking to their assigned one. The EM does the opposite — it reroutes to increasingly distant patches.

## Three problems, not one

The diagnostic decomposed what looked like a single calibration gap into three distinct root causes, each needing a different fix:

- **Baseline geometry** — the 18% error at 1.0 w/p exists before any steering fires. Mining target placement or NavMesh path length is off. Independent of the steering model.
- **Steering overdrive** — at 1.5-2.0 w/p, K and R push too aggressively. This is the tuning problem the existing constants were designed to solve.
- **Reroute cascade** — at 3.0+ w/p, the deflection threshold triggers pathological repath loops. An architectural change, not a parameter sweep. SC2's queuing-and-grab behaviour at high saturation is fundamentally different from the EM's walk-and-reroute model.

The economy impact was hiding this. Income drops at high saturation for both SC2 and the EM — the curve shapes look similar. But the mechanism producing the drop is completely different. SC2 workers lose income because they wait. EM workers lose income because they walk in circles.

Knowing *why* the numbers match badly is more useful than knowing *that* they match badly. Each of the three problems has a different fix path, a different priority, and a different expected impact on economy accuracy. The instrumentation cost was 20 lines of production code and an afternoon. The data it surfaced will shape the next month of physics work.
