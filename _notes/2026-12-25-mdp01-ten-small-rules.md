---
layout: post
title: "Ten Small Rules"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, fixed-point, pathfinding, testing]
series: issue-841-cached-vs-per-loop-direction
---

# Ten Small Rules

Yesterday [22 recorded walks](2026-12-24-mdp01-eight-of-eight-and-one-in-3573.md) in our StarCraft II emulator still differed from the real game. Now it is 4 out of 4739. I'm less happy about that than I expected to be.

## The one that came out simple

A worker cutting a corner sometimes ends its step too close to a mineral patch, and SC2 pushes it back out to 1024 units, a quarter of a tile. Claude and I had 5230 recorded pushes and tried to write that as a formula: a direction times a distance, a position times a factor. The best one got 5077 right.

There is no formula. SC2 searches. It doubles the distance from the corner until that is far enough, then keeps halving between too near and far enough, in whole numbers, until nothing changes.

![SC2 finds the place by doubling once and then halving](images/2026-12-25-halving.svg)

That gives 5230 out of 5230, with nothing fitted. The formulas came close because repeated halving adds up to a half, a quarter, an eighth of the way.

The same search also places the points a worker steers for when it rounds a corner. We hadn't gone looking for that. One mechanism turning up in two places is what a real rule looks like.

## The ones that didn't

Choosing *which* corner point to steer for went differently. Each open walk we closed seemed to need another small rule. Drop a point that is nearer than your last step. Let go of the last point early, but only on the way out. Allow one more point round the same corner, but never two.

I asked whether we were swapping something simple for a lot of micro-management, because what SC2 does usually turns out to be simple and universal. So we switched each rule off on its own and replayed every walk.

![How many exact walks need each rule](images/2026-12-25-rule-support.svg)

One rule carries 480 walks. Several carry four or fewer, all recorded on two bases of one map. Two more carried none at all and are gone, and one of those had been written up as settled.

One of the zeros still in there is a constant, 395, which we had fitted to a single start that is still wrong. It is now labelled a guess.

The clearest sign is the direction. On the way out, the worker first takes the point whose edge it crosses first. Apply that on the way home and three exact walks break. I don't believe SC2 has one path finder for going to work and another for coming back. We have described what its path finder does without finding out what it is.

## Frozen

The small rules stay, because they reproduce what we recorded. No new one goes in, not even to close the last four walks.

The first candidate to replace them comes from Blizzard's own 2011 GDC talk: search across the triangles of the walking mesh, pull the path tight round the corners, and let each unit remember only its next two steps. If that is right, all ten effects should fall out without being told, in both directions.

It may not be right. But I now have a list of ten things the real rule has to explain, and four walks that will tell me if it doesn't.
