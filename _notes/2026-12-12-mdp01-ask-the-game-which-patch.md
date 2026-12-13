---
layout: post
title: "Ask the Game Which Patch"
date: 2026-12-12
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, sc2-physics, mining, worker-retargeting, calibration]
series: issue-840-initial-assignment-distribution
---

# Ask the Game Which Patch

For weeks the notes on worker redistribution contradicted themselves. One section said SC2 spreads workers at the moment the command is issued. Another said it resolves contention when they arrive. Both were backed by data, and both were inferred from the same thing: where a probe was and which way it was facing.

I told Claude this would be a verification day. No code, no theories, only experiments in the real game.

## The order already says where the probe is going

Position inference was the problem. A probe heading for one patch passes within a fraction of a unit of its neighbour, and the neighbour's dock can sit inside the first patch's outline. We had been reading "which patch" off coordinates that can't answer the question.

SC2 answers it directly. Every unit's order carries the tag of the thing it's targeting. Claude wrote a recorder that logs that tag for every probe on every game loop, alongside position. From then on a retarget wasn't a judgement call. It's the loop where the tag changes.

## Nothing is turned away early

We sent 2, 3, 4, 5, 8, 9, 12 and 16 probes to a single patch. In every run, every probe walked all the way to that patch. The first to arrive kept it. The rest had their order changed one or two loops after reaching the dock.

![Five probes sent to one patch](images/2026-12-12-retarget-at-dock.svg)

Not one probe was redirected at the source. Eight probes ended one per patch across all eight patches. An older table in our notes showed a lopsided spread for the same test; we couldn't reproduce it.

I wondered whether selecting five probes and issuing one command behaves differently from five separate commands. It doesn't. Same arrivals, same retargets.

Sustained mining told the same story at scale: 49 retargets, all 49 at the dock. A probe's next trip starts at the patch it last mined, 179 trips out of 179. There's no sticky home patch. Our emulator has one, and reroutes only from home. Both are wrong.

The dock point turned out simple too. It's where the straight line from the probe to the patch centre crosses the footprint expanded by the probe's radius. The probe stops on the first loop it's inside that outline.

## Which neighbour gets the overflow

This is the part still open. I asked which side fills first when there are empty patches left and right, and we recorded 3, 5, 7 and 8 probes against every patch to find out.

Nearest by straight-line distance explained 116 of 156 redirects. I suggested the game might request a path to each empty patch and compare lengths. Claude measured every walked dock-to-dock path and scored it: 117 of 163. No better.

Then I pointed out that every time we've matched SC2, it was because we found the cheapest way to compute something. Claude tried a family of cheap metrics. Manhattan distance between patch centres, measured from the patch the probe was sent to, explains 141 of 156.

That's a candidate, not a result. Most of the misses skip the same patch for one farther away, and I don't know why. The rule for when a probe stays and queues instead of moving on is also unresolved. Both go back to the game before they go into the emulator.

Three things are settled enough to build: no home patch, retarget only at the dock, and the dock point.
