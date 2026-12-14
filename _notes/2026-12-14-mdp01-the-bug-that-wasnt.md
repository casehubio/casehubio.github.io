---
layout: post
title: "The Bug That Wasn't"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, sc2-physics, mining, dock-evacuation, calibration, geometry]
---

# The Bug That Wasn't

Three pieces of geometry calibration work, one surprise.

The 2+ at dock evacuation was the simple one. SC2 workers always leave a mineral dock when two or more workers are already there — 189 of 191 recorded arrivals confirm it. But in the emulator, the code counted `miners.size()` for dock occupancy, and `MAX_MINERS` is 1. The two-plus branch in the arrival decision could never fire. Dead code, in production, for months.

The fix counts workers physically at the dock — active miners (excluding those in their 8-loop post-harvest pause, who don't count as occupants in SC2) plus workers waiting for access. At 4.5 workers per patch, the walk distance dropped from 3.68 to 3.43 units — dead-on SC2's measured 3.43. The whole gap at high saturation was workers piling up at docks the emulator never evacuated.

![Dock counting before and after](images/2026-12-14-dock-counting.svg)

The interesting part came from the investigation, not the fix. After the geometry corrections in the previous session — per-approach dock points, chamfered-octagon deposit headings — the 1.0 w/p walk distance had dropped from -0.7% to -2.5% relative to SC2's 2.92-unit baseline. Three hypotheses: measurement truncation in the walk accumulator, a geometry error at the dock or deposit endpoints, or the approach direction shifting the dock to the wrong face.

We chased all three. The walk accumulator snaps `position = targetPosition` in every arrival path before measuring — no truncation. The approach direction from the deposit edge versus the base centre shifts the dock by 0.0001 units on TorchesAIE geometry — nothing. Dock coordinates matched SC2 within 0.008 units on clean patches.

The answer was none of the above. SC2's `clean-8w` profiler recording — the one that produced the 2.92-unit baseline — assigns its 8 workers to only 6 of 8 patches. Patches p-0 and p-1 each get two workers, while p-3 and p-6 sit empty. The contention on those shared patches inflates SC2's walks by half a unit per trip. The emulator distributes one worker per patch, correctly, so its walks are shorter.

On the matched patches — p-2 and p-4, where both SC2 and the emulator have one uncontested worker — the emulator's walk distances are within 0.044 and 0.090 units of SC2. The geometry corrections from the previous session were right all along. The -2.5% was a comparison against the wrong baseline.

![Per-patch walk comparison](images/2026-12-14-per-patch-comparison.svg)

The chamfered-octagon deposit model got its own verification pass. `NEXUS_CHAMFER = 1.5` was fitted to 8 measured deposit distances, and the question was whether a parameter fitted to 8 points might be overfitted. A sweep from 0.5 to 2.5 in quarter-unit steps settled it: chamfer 1.5 gives an RMSE of 0.017 units, the next-best alternatives at 1.25 and 1.75 sit at 0.11 — six and a half times worse. No other value comes close to matching all three angle groups (face-normal, chamfer, diagonal) simultaneously. It is the unique minimum, though not verified against SC2's source data — the CASC archives aren't extractable from the CLI, and the 0.017-unit residual means the octagonal model approximates SC2's actual deposit boundary rather than modelling it perfectly.

The practical outcome: the emulator's dock and deposit geometry is validated. What remains is a clean 1-per-patch SC2 recording to establish the true contention-free baseline, and re-measurement at 2.0 and 3.0 workers per patch where the reroute timing still needs calibration.
