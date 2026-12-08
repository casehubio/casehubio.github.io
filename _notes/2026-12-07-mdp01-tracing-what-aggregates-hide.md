---
layout: post
title: "Tracing What Aggregates Hide"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [economy, sc2-physics, walk-distance, calibration, trace-comparison]
series: issue-831-auto-mining-patch-selection
---

# Tracing What Aggregates Hide

The walk distance gap at 3.0 workers-per-patch has been the biggest open problem in QuarkMind's economy model for months. SC2 workers walk 4.43 units per gather trip at this saturation. The EM walked 2.95 — a 33% undershoot that cascaded into a 30% mineral income error at single-base saturation.

I went into this session with a clear sequence: run SC2 experiments with minimum workers, understand the routing geometry, then model the mechanism. What I didn't expect was that the mechanism would turn out to be three different things depending on when you look.

## The experiments

I recorded four datasets from live SC2 on TorchesAIE: a probe routing around a mineral patch (#835), a probe routing around the Nexus (#836), two probes contending for one patch (#837), and three probes contending for one patch (#837).

The obstacle routing experiments settled a question that had been open since the steering model was removed in #826: does SC2 use sharp A*-style direction changes or smooth steering curves? The answer is smooth curves with no deceleration — workers maintain a constant 0.1757 units/loop through every direction change. The clearance distance is the Minkowski sum (obstacle half-extent plus probe radius), and it scales proportionally with obstacle size. The EM's A* pathfinding produces slightly different geometry but the walk distance impact is small.

The contention experiments were more interesting — and initially misleading.

## The misleading experiment

When I sent two probes to gather from the same patch, SC2 immediately distributed them: one stayed on the target, the other was permanently redirected to a neighbour. The assignment never changed across 20+ cycles. Clean, deterministic, permanent.

This looked like the answer. SC2 distributes workers at assignment time. The EM's reactive wait-then-reroute mechanism was wrong. I documented it, updated the fix path, and was ready to implement permanent assignment.

Then I analysed the existing profiler data at 24 workers — data we already had from prior sessions.

Workers switch patches on 29% of trips. The assignment is not permanent at scale. The contention experiment had been testing explicit `HARVEST_GATHER` to a single patch, which triggers SC2's initial assignment logic. During sustained mining, SC2 uses a completely different mechanism: per-trip patch selection based on current occupancy.

## The reroute mechanism

A detailed per-loop trace analysis of the 24-worker data revealed three distinct rerouting behaviours:

**At-patch arrival (70% of reroutes):** The worker walks all the way to its home patch, finds it occupied, and either leaves immediately (if an alternative is free) or waits 58–93 loops (if nothing's available). The wait distribution is bimodal — instant departure or long wait, nothing in between.

**Mid-walk (17%):** The worker changes heading partway through the gather leg, redirecting to a different patch before reaching home.

**From-base (13%):** The worker heads directly toward an alternative from the deposit position, never walking toward home at all.

The 30-loop `REROUTE_THRESHOLD` that had been in the EM code was surprisingly close to the SC2 mean wait time for long-waiters (30.8 loops). But it was averaging a bimodal distribution — delaying the 70% that should be instant while barely affecting the 30% that wait longer anyway.

## The geometric insight

I implemented the mechanism: workers walk to their home patch, reroute on arrival if occupied, with a timing-aware from-base check for cases where the miner will still be there on arrival. The reroute rate converged — 29% in the EM versus 28% in SC2 at 3.0 w/p.

But the walk distance was still wrong. The EM produced 7.03 units per rerouted trip. SC2 produced 4.88. Same rate, different geometry.

This is where the trace comparison paid off. I recorded per-loop position traces from both systems and plotted the actual paths. The SC2 away trips were straight lines from the base to various patches — indistinguishable from home trips. The EM away trips were V-shapes: base to home, then home to alternative.

The aggregate statistics had matched (rate, home walk distance) while hiding a fundamental geometric difference. SC2 sends 30% of rerouted workers directly to alternatives from the base. The EM was sending 100% via home first. The two-segment V-shaped detour doubled the per-trip walk distance for rerouted trips.

## Where it stands

The 3.0 w/p walk distance went from -33.4% to +10.1% — not converged, but the mechanism is verified against per-loop SC2 traces. The remaining gap at 1.5–2.0 w/p points to initial worker distribution differences between the EM and SC2 at lower saturation levels.

The broader lesson is about calibration methodology. Aggregate metrics are seductive because they're easy to compare: mean, rate, distribution. But two fundamentally different routing strategies can produce matching aggregates. It took per-loop path traces — 105,000 observations plotted as spatial trajectories — to reveal what the means had hidden.
