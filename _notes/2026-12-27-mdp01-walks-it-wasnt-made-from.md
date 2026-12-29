---
layout: post
title: "Walks It Wasn't Made From"
date: 2026-12-27
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, pathfinding, navmesh, fixed-point]
series: issue-916-one-rule-round-corners
---

# Walks It Wasn't Made From

[The Textbook Was Right](2026-12-25-mdp02-the-textbook-was-right.md) ended with a harder test: StarCraft II workers walking from one mineral patch straight to another. The path finder Claude and I had built was exact on 4740 of 4744 recorded walks. On these new ones it was wrong for 30 of 108, and that was a worker alone on the map.

The embarrassing part came next. We already had 3558 walks of that kind in older recordings, where SC2 itself sends a worker on because its patch is taken. Neither our script nor our test read them, because the order changes on the way. On those it was wrong 840 times.

So "4740 of 4744" was true and said much less than I thought. All those walks went between the nexus and a patch.

## A mirror that doesn't mirror

The map has two bases, one the mirror image of the other, and SC2 seemed to steer for slightly different points on each. One unit in 4096, on one base and not the other. It looked like noise, or like another small rule.

It's rounding. SC2 rounds a corner point down on the axes of the map, and down doesn't mirror. A coordinate of -210.3 becomes -211. On the other base the same corner is at +210.3 and becomes 210.

![The same corner on two mirrored bases, rounded down on the map's axes](images/2026-12-27-rounding-does-not-mirror.svg)

That one change made 122 walks exact, and it replaced two separate ways of rounding we'd had before.

## The geyser had ears

Some workers leaving one patch steered for a point no corner on our map could explain. Everything we knew about footprints came from the game's own data files, so I trusted the shapes. The files come in layers, though, one for each expansion, and a later layer replaces an earlier one. We had read the first and stopped.

![The geyser footprint in the first data layer and in the one that replaces it](images/2026-12-27-geyser-footprint.svg)

In the current layer a free geyser isn't a square. It has a slanted ear on each corner, 16 corners in all, and the odd point sits on an edge to one of them. Another 61 walks came right, 13 went wrong, and we added no rule at all.

## Often it was us

The largest single gain after the rounding was a mistake in how we read the recordings. We took any step shorter than expected as braking. A worker pushed away from a corner also takes a short step. Telling the two apart fixed 114 walks, and SC2 had done nothing unusual in any of them.

I'd now check our own reading before suspecting the game. It's cheaper, and it has been the answer often enough.

## One door it won't use

The 3558 walks are down from 840 wrong to 371, counted a little more strictly than at the start. Four corner points account for 278 of the 402 walks still open across all recordings, which is a much better list to work from than 402 separate problems.

The biggest group is one I can't explain. Patch 7 can be entered from the left or from below. Every way of measuring the path we have tried says left is shorter, and SC2 goes round to the lower side every time. The patch next to it has a side just like that one, and there workers walk straight in.

With that side closed by hand, and the triangles next to it cut the way SC2 cuts them, more than a hundred walks became exact. We haven't, because "patch 7 is special" is how we got ten small rules in the first place.
