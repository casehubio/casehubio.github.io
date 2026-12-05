---
layout: post
title: "The Geyser That Didn't Wait"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, gas-harvesting, physics, calibration]
---

# The Geyser That Didn't Wait

SC2 gas workers don't stop at the geyser door. They walk in at speed.

The per-loop SC2 data from #777 showed this clearly: the to-geyser walk takes 46 loops, the return walk takes 52. Same distance, same path, six loops apart. The difference is the entry speed — the worker enters the geyser at 0.106 u/loop, roughly 60% of its maximum speed, while the deposit at the base requires near-stop at 0.047 u/loop. The geyser absorbs the worker mid-deceleration; the base makes it wait.

The EM had been treating both walks symmetrically. Walk to geyser, decelerate to zero, enter. Walk to base, decelerate to zero, deposit. The old `GAS_INTERACTION_RADIUS` check — a 5u straight-line distance from the geyser centre — tried to catch this early entry, but it was geometry-dependent. It fired on one TorchesAIE geyser and not the other, depending on the A* path's approach angle.

## The Physics-Based Fix

The replacement is a computed entry distance derived from the entry speed fraction:

```
entrySpeed = 0.6 × MAX_SPEED = 2.364 u/s
entryDist  = entrySpeed² / (2 × DECELERATION) = 0.57u
```

When the worker is on its final approach and within 0.57u of the gasTarget edge point, it enters the geyser immediately. The distance is approach-angle independent because it's measured from the target, not the geyser centre. Worker speed resets to zero on exit — the geyser absorbs the worker's motion, so the return walk starts from rest.

![Gas walk asymmetry — entry at speed](images/gas-entry-at-speed.svg)

## The Discrete Oscillation Problem

The measured EM entry speed is 39% of max, not the SC2's 60%. The gap comes from the discrete simulation's deceleration model. Near the deceleration zone boundary, the worker oscillates:

1. Distance drops below `decelDist` → worker decelerates to 3.72 u/s
2. After the step, the smaller `decelDist` at 3.72 is now less than the remaining distance
3. Worker re-accelerates to 3.94 u/s
4. Cycle repeats

The speed toggles between 3.94 and 3.72 for several loops until the worker is close enough for sustained deceleration. By then, it's well past the 60% threshold. The root cause is Euler-explicit integration — the position step uses the already-updated velocity, creating a systematic one-step lag. Semi-implicit Euler (use the new velocity for the decelDist check) would fix it, but that's a separate issue (#827).

## What It Changes

The total gas cycle time is unchanged — the loops saved on approach are spent on a longer return walk (the exit position is 0.57u further from the base). The asymmetry is real but the throughput is neutral. At close geyser distances (5u), the entry-at-speed effect is proportionally larger, pushing the 1-worker gas rate from 38% to 42% above Liquipedia — still within the expected overshoot from flat-grid walks.

The fix closes #784 and largely addresses #781 (geometry-dependent radius). The `GAS_INTERACTION_RADIUS` config property and field are removed — replaced by `starcraft.physics.gas.entry-speed-fraction`. Multi-distance SC2 recording (#782) would validate whether the 0.6 fraction is distance-independent or needs a distance-dependent model.
