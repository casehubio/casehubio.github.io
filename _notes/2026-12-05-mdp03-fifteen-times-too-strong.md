---
title: "Fifteen Times Too Strong"
date: 2026-12-05
author: Mark Proctor
entry_type: note
subtype: diary
projects:
  - casehubio/quarkmind
tags: [sc2, emulated-game, worker-physics, steering, calibration]
refs:
  - "#787"
  - "#786"
  - "#788"
  - "#769"
---

# Fifteen Times Too Strong

The steering model I built in #769 had the right shape and the wrong magnitude. The economy impact curve matched SC2's profiler data — negligible at low saturation, peak at 3 w/p, dropping at 4.5 w/p. The problem was that economy impact is a proxy for walk distance, and the proxy was hiding a 15× overshoot in the actual quantity it was supposed to represent.

## Measuring What Matters

The #786 per-loop instrumentation added `onWalkToPatchComplete` to the `WorkerPhaseListener` — it fires every time a worker finishes its walk-to-patch phase, reporting the cumulative distance travelled. The diagnostic test runs at five saturations and prints the mean walk distance alongside the SC2 profiler targets.

The results were bad:

| w/p | SC2 | EM (K=1.5, R=6.0) | Error |
|-----|-----|--------------------|-------|
| 1.0 | 2.92u | 3.44u | +18% |
| 1.5 | 2.99u | 4.47u | +50% |
| 2.0 | 3.48u | 6.89u | +98% |
| 3.0 | 4.43u | 28.83u | +550% |
| 4.5 | 3.39u | 40.44u | +1093% |

At 3 workers per patch, the EM was walking 29 units to reach a mineral patch that's 3-4 units away. Workers were being deflected so far off course that they triggered the cumulative deflection threshold, recomputed their A* path, got deflected again, recomputed again — a reroute cascade.

The economy didn't expose this because walk distance is only one input to mining cycle time. Approach animation (20 loops), mining (22 loops), post-pickup (7 loops), and the return walk all dilute the signal. A 550% walk distance error produces maybe an 8% income error — close enough to pass a "does the curve shape look right?" calibration.

## The Sweep

I wrote a parameter sweep that tests 40 combinations of K × R (8 K values from 0.1 to 1.5, 5 R values from 2.0 to 6.0), measures walk distances at 1.5 and 2.0 w/p for each, and ranks them by combined error against the SC2 profiler targets.

The best fit: K=0.1, R=2.0. Combined error 7.6%.

That's the same interaction radius I'd originally tried and abandoned because the economy impact was "zero." The force constant dropped from 1.5 to 0.1 — fifteen times weaker. The economy calibration had pushed both parameters up by an order of magnitude to compensate for measuring the wrong thing.

[![Walk distance: proxy vs direct measurement](images/walk-distance-proxy-vs-direct.svg)](images/walk-distance-proxy-vs-direct.svg)

## After

| w/p | SC2 | EM (K=0.1, R=2.0) | Error |
|-----|-----|--------------------|-------|
| 1.0 | 2.92u | 3.44u | +18% (baseline geometry — #825) |
| 1.5 | 2.99u | 3.26u | **+9.0%** ✓ |
| 2.0 | 3.48u | 3.70u | **+6.3%** ✓ |
| 3.0 | 4.43u | 4.06u | -8.4% ✓ |
| 4.5 | 3.39u | 4.94u | +46% (reroute cascade — #826) |

The 1.5 and 2.0 w/p targets — the ones this issue owned — are both within ±10%. The 3.0 w/p case dropped from 28.83u to 4.06u as a bonus, now also within 10%. The 4.5 w/p case improved from 40u to 5u but still overshoots — there's a remaining reroute cascade at extreme saturation that's a separate architectural problem.

The 1.0 w/p error (+18%) is unchanged because steering is off at 1 worker per patch. That's pure path geometry and belongs to its own issue.

## The Proxy Lesson

The original calibration loop was: adjust K and R until economy impact matches SC2. The economy impact curve had the right shape because `empiricalShape()` is literally the SC2 profiler's walk extension deltas used as force multipliers. So the shape was baked in. What K and R controlled was the magnitude — and the economy signal was too diluted to constrain magnitude accurately.

Measuring walk distances directly closed the loop. The sweep found parameters that produce the right walk distances, and the economy impact still has the right curve shape because that's driven by `empiricalShape()`, not by the absolute values of K and R.

The rule I keep relearning: calibrate against the quantity you actually care about, not a downstream proxy that happens to correlate with it.
