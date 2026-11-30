---
layout: post
title: "The Collision That Can't Happen"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, gas-mining, collision, geometry, calibration]
---

# The Collision That Can't Happen

When we prototyped gas worker walk collision back in #689, the idea was sound: workers heading to different geysers at the same base share overlapping paths. If those paths cross within a 1.5u collision diameter, the workers slow each other down — a physics-based explanation for why dual-geyser gas income isn't exactly double single-geyser.

On TorchesAIE (our calibration map), the cross-geyser walk paths are 1.78u apart. Close, but just outside the collision window. The congestion model — adding deposit delay per extra gas worker — fit the data better and was simpler. Walk collision was removed.

But TorchesAIE is one map. What about maps where the geysers are closer together?

## The angular separation survey

The critical variable isn't the raw distance between geysers — it's the angle they subtend from the town hall. Two geysers 4u apart but on opposite sides of the TH have walk paths that never cross. Two geysers 4u apart on the same side create paths that converge near the TH door.

I wrote a diagnostic that scans every replay in the corpus — 744 replays across 51 distinct maps from ladder and tournament pools. For each base, it extracts the natural geyser positions (UnitBorn at game start), finds the nearest town hall, and computes the angular separation.

![Geyser angular separation survey](images/geyser-angle-survey.svg)

The results surprised me. Eight maps have close-angle geysers — angles below 40° from the TH centre:

| Map | Min angle | Inter-geyser distance |
|-----|-----------|----------------------|
| Mothership LE | 29.7° | 4.0u |
| Turbo Cruise '84 LE | 31.9° | 4.0u |
| At Eternity's Edge LE | 37.1° | 5.0u |
| Deathaura LE | 37.1° | 5.0u |
| Ley Lines | 37.1° | 5.0u |
| Lockdown LE | 37.1° | 5.0u |
| Magannatha LE | 37.1° | 5.0u |
| Rorschach LE | 37.1° | 5.0u |

That's 15.7% of all bases in the dataset. Not negligible.

## The walk path separation kills it

But angle alone doesn't tell the full story. What matters is where the actual walk paths come closest — the midpoint between TH and geyser, where workers heading to different geysers are most likely to interfere.

At the midpoint, even Mothership LE (the tightest angle at 29.7°) has a path separation of approximately 2.0u. The collision diameter is 1.5u. Walk collision between cross-geyser workers is geometrically impossible on every map in the ladder and tournament pool.

The reason is simple: geysers sit 7-8u from the TH. At that distance, even a 30° angular separation creates enough lateral spread at the midpoint to keep workers out of each other's collision radius.

## What this closes

The congestion model from #689 (deposit delay per extra worker) turned out to be unnecessary too — SC2 dual-geyser shows no throughput penalty versus two independent single-geyser setups. It was removed in #696. The gas asymmetry (#689 found) was real, but its cause was approach docking calibration, not physical interaction between workers.

Walk collision doesn't need re-enabling. The geometry makes it a non-mechanism on every competitive map. For it to matter, you'd need geysers within about 3u of each other at a TH distance of 7u — an angle of roughly 25°. No ladder map comes close.
