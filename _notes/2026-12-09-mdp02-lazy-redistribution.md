---
layout: post
title: "The Slot Reservation That Prevented Contention"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, walk-distance, sc2-physics, contention, auto-mining]
series: issue-840-initial-assignment-distribution
---

# The Slot Reservation That Prevented Contention

I went into this session thinking the 4.5 w/p walk distance gap (-14%) was a distribution problem. Workers weren't spread across patches the way SC2 spreads them, so they walked shorter distances. The fix seemed obvious: tune the distribution algorithm to match SC2's concentration pattern.

It wasn't a distribution problem.

## The incremental test that broke the hypothesis

The session's key move was building a test that adds workers one at a time — 1 probe, verify walk, add a 2nd, verify, up to 36. Not the usual "create all 36 at once and measure the aggregate." One at a time, watching what happens at each step.

The results were immediate and clear:

| Workers | EM walk | SC2 target | What we saw |
|---------|---------|------------|-------------|
| 1-8 | 2.46→2.91u | 2.92u | Converging correctly |
| 9-16 | ~2.90u | — | Flat. No increase. |
| 17-36 | ~2.93u | 3.39-4.43u | Still flat. Zero reroutes. |

Walk distance stayed flat regardless of how many workers shared patches. SC2's walk increases from 2.92u at 8 workers to 4.43u at 24 — a 52% increase driven by contention. The EM showed nothing. Zero reroutes at every saturation level.

## Why SC2 walks get longer

The existing SC2 profiler data told the story. At 16 workers (2.0 w/p), 8 of 23 workers switch patches between trips. Per-loop position traces showed walks of 11-14u — a worker walking the full distance to its home patch, finding it occupied by another miner, waiting, then walking to a distant alternative. The rerouted trip is roughly 2× a normal trip.

The mechanism is lazy redistribution. SC2 workers don't check whether their home patch is free before walking. They always walk home. If home is occupied when they arrive, they wait briefly then reroute to the nearest available alternative. Next trip, they walk home again. The reroute is a temporary detour — the home assignment is sticky.

This creates walk extension proportional to saturation. At 2.0 w/p, ~12% of trips hit contention. At 3.0 w/p, ~29%. At 4.5 w/p it drops back to ~0% because all patches are equally loaded and there's nowhere better to reroute to.

![Lazy redistribution mechanism](images/2026-12-09-lazy-redistribution.svg)

## What the EM was doing wrong

The EM's `returnToPatchOrReassign` did the opposite of SC2. Before walking, it estimated whether the home patch would still be occupied on arrival. If yes, it rerouted directly to an alternative — skipping the walk home entirely. This is assignment-time slot reservation: the worker checks occupancy at the moment of departure, not on arrival.

With slot reservation, workers never contend. They always find a free patch because the check happens before anyone else has committed. The result: zero reroutes, flat walk distance, no contention at any saturation level.

The irony is that this was an optimisation. It made workers more efficient — fewer wasted trips, shorter walks. But SC2 isn't optimal. SC2 workers waste time walking to occupied patches. The waste IS the mechanism that creates realistic walk distance profiles.

## Three changes

The fix was straightforward once I understood the mechanism:

1. **Remove the from-base reroute.** `returnToPatchOrReassign` now always walks to home. No occupancy check before departure.

2. **Keep homePatch sticky.** When a worker reroutes on arrival at an occupied patch, the alternative doesn't become the new home. The worker returns to its original home next trip — creating the per-trip switching that SC2 exhibits.

3. **Rally-position spawn.** `onWorkerProducedAtBase` now spawns workers at the Nexus edge toward minerals, not at the Nexus centre. Workers spawning inside the Nexus footprint couldn't pathfind with NavMesh — they silently went idle.

The rally spawn fix was a bonus discovery from the incremental test. Workers 17+ showed zero walk distance — they weren't mining at all. The incremental approach caught it immediately because each worker's contribution was visible.

## Where it stands

| w/p | SC2 | EM before | EM after | Status |
|-----|-----|-----------|----------|--------|
| 1.0 | 2.92u | 2.90u (-0.7%) | 2.90u (-0.7%) | Converged |
| 1.5 | 2.99u | 2.96u (-1.0%) | 2.96u (-1.0%) | Converged |
| 2.0 | 3.48u | 3.62u (+4.0%) | 3.56u (+2.3%) | Improved |
| 3.0 | 4.43u | 4.26u (-3.8%) | 3.84u (-13.3%) | Regressed |
| 4.5 | 3.39u | 2.92u (-13.9%) | 2.92u (-13.9%) | Unchanged |

2.0 w/p improved — 156 reroutes now fire where there were zero. The mechanism works. But 3.0 and 4.5 w/p are still off because the initial distribution doesn't concentrate workers on nearest patches the way SC2 does. SC2 produces [8,7,7,5,4,2,2,1] at 36 workers. The EM's weighted assignment produces [7,6,5,5,4,4,3,2] — too spread out. More concentration means more workers sharing the nearest patches, which means more arrival contention, which means more walk extension.

The remaining work is distribution tuning — matching SC2's concentration pattern one worker at a time. The contention mechanism is in place. It just needs the right fuel.
