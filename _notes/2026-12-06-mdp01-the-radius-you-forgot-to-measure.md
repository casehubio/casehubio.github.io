---
layout: post
title: "The Radius You Forgot to Measure"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, economy, calibration, physics]
series: issue-827-discrete-decel-oscilla
---

# The Radius You Forgot to Measure

Three separate calibration fixes in one session. Each one closed a gap and immediately revealed where the next one was hiding.

The starting point was an 18% overshoot in baseline walk-to-patch distance — workers walking 3.44u where SC2 profiler data said 2.92u. No steering active. No contention. Just geometry. We'd been calibrating steering constants for weeks, never questioning whether the baseline distance was correct.

## Where the 18% was hiding

The first instinct was synthetic patch placement. The EM places 4 close patches at 6.7u and 4 far patches at 7.5u from the town hall centre. SC2's TorchesAIE has patches ranging from 6.0u to 7.6u. Maybe the synthetic layout was just too far?

It wasn't. We loaded the real TorchesAIE patch positions from the calibration baseline — the actual coordinates SC2 uses — and measured 3.43u. Almost identical to the synthetic 3.44u. The gap wasn't in the layout.

The edge-to-edge walk formula is straightforward: `patch_centre_distance - MINERAL_PATCH_RADIUS - TOWN_HALL_RADIUS`. With an average patch distance of 7.08u on TorchesAIE, the sum of the two radii should be 7.08 - 2.92 = 4.16u. We had 1.0 + 2.75 = 3.75u. A 0.41u shortfall.

`MINERAL_PATCH_RADIUS` had been 1.0 since the original worker simulation — the half-width of a 2×1 tile mineral patch. Reasonable on paper. But SC2 workers don't walk to the tile edge. They stop at the mining interaction point, roughly 0.5u before the physical edge, where the mining animation begins. The effective radius is 1.5, not 1.0.

Increasing `MINERAL_PATCH_RADIUS` from 1.0 to 1.5 dropped the walk distance from 3.43u to 2.97u — within 2% of SC2's 2.92u.

![Walk distance convergence across saturations](images/2026-12-06-walk-distance-convergence.svg)

## Return-leg steering

The session also added return-leg steering — extending the approach steering model to workers walking back to the town hall. SC2 profiler data showed return walks extending by +0.37u at 4.5 workers per patch, a 12.6% increase the EM wasn't modelling.

The interesting part was the repulsion source model. Approach steering uses stationary miners and waiters at patches — they're always there, predictable. For the return leg, we first tried walker-vs-walker repulsion: other workers also heading back to the town hall. At any given game loop, only 4 out of 36 workers were returning, with one close pair. The effect was negligible.

The model that worked: all mineral workers at the same base as repulsion sources — not just walkers but everyone mining, waiting, depositing, approaching. Returning workers walk through the congested mineral line area, steering around the same crowd the approach workers navigate. With K_return=0.02 (one-fifth of the approach constant), the return-leg extension at 3.0 w/p matched SC2 within 0.02u.

## The convergence pattern

Each fix this session followed the same arc: a gap in the data, a wrong assumption about what caused it, then a measurement that pointed somewhere unexpected.

The deceleration oscillation fix from the prior session raised entry speed from 39% to 61%. That exposed the return-leg walk gap. The return-leg steering exposed the baseline geometry gap. The geometry fix exposed the config desynchronisation — `application.properties` still declared the old 1.0 radius.

Four saturations now sit within ±5% of SC2. The remaining outlier — 4.5 w/p at +89% — is a different category of problem: a reroute cascade where workers at extreme oversaturation spiral between patches instead of settling. That's architectural, not a constant to tune.

The walk distance validation table in `docs/sc2-physics-constants.md` tells the full story. A month ago, every row was red. Now four of five are green. The fifth needs surgery, not calibration.
