---
layout: post
title: "Two Wrong Numbers and a Straight Line"
date: 2026-12-11
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, walk-distance, sc2-physics, deposit-model, calibration]
series: issue-840-initial-assignment-distribution
---

# Two Wrong Numbers and a Straight Line

The walk distance gap at 1.0 w/p was -15%. The handoff said to investigate why the rectangular deposit model — geometrically correct to 0.006u — produced walks 0.44u too short. I spent the session discovering that both the model and the target it was measured against were wrong.

## The deposit model that worked at one angle

The previous session changed the deposit model from circular to rectangular based on a single comparison: worker on p2, heading ~17° from the x-axis, where the rectangular edge point matched SC2's deposit position to 0.006u. The circular model was 0.127u off at that angle. Seemed definitive.

It wasn't. That heading happens to be where circular and rectangular converge — the ray exits through the x-edge of the Nexus rectangle, and at near-axis angles the rectangular boundary is close to the inscribed circle. The validation was real but the generalisation was wrong.

An 8-heading walk-to-patch RMSE comparison across all workers told the full story: circular 0.069u, rectangular 0.473u. The rectangular model is 6.8× worse. At 42° from the x-axis, the rectangular deposit pushes the deposit point to 3.88u from base centre — SC2's actual deposit distance varies only ±6% around 2.874u, consistent with circular geometry. The rectangular model was compressing the walk-to-patch distance by over a unit at oblique headings.

![Circular vs rectangular deposit model](images/deposit-model-comparison.svg)

Reverting to the circular model that an earlier session had already validated brought 1.0 w/p from -15% to -5.1%.

## The target that came from the wrong base

That -5.1% bothered me. The dock direction analysis — per-loop position extraction for all 8 workers — showed dock positions matching SC2 within 0.002u. If both endpoints are correct, the walk distance between them must be correct. Where's the gap?

The SC2 target was 2.92u, extracted from the bottom-base profiler data (`mineral-8w-run1.json`). The EM test ran on the top base. I'd assumed TorchesAIE was symmetric. It is — but I had the wrong patch positions for the bottom base.

The 8 nearest patches to the bottom base at (124.5, 48.5) are at x = 125–132, to the **right** of the base. I'd been using positions at x = 118–125, to the **left** — a mirror image that happened to produce a plausible-looking mineral line but with completely different distances. The actual bottom-base patches have identical distances to the top-base patches (180° rotational symmetry around the map centre, not the base centre).

With the correct positions, re-extracting the SC2 per-worker walk distances from the profiler data gave a mean of 2.829u — not 2.92u.

The EM with circular deposit on the correct layout: 2.826u.

That's -0.1%.

## The path that was always straight

Before reaching the target correction, I traced the actual walk paths pixel by pixel. The question: does SC2 walk a straight line from deposit to dock, or does NavMesh routing add distance?

Both paths are perfectly straight. Max perpendicular deviation from the start-end line: SC2 0.0016u, EM 0.0014u. Same heading (~-85.3°), same trajectory. The geometry was correct all along — the EM's physics engine produces the right path and the right walk distance for a given pair of endpoints.

The gap was never in the physics. It was in the reference data.

## What this changes

The 1.0 w/p walk distance — pure geometry, zero reroutes, the most fundamental validation point — is converged. The circular deposit model, validated at 8 heading angles, produces the correct deposit-to-dock distance on the correct mineral layout.

The SC2 targets at 1.5–4.5 w/p need re-extraction from profiler data at those saturations. The numbers currently in the test may carry the same measurement error that inflated the 1.0 w/p target from 2.829u to 2.92u. Until those are corrected, the regressions at higher saturations can't be properly assessed.
