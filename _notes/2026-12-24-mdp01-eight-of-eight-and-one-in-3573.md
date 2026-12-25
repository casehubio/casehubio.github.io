---
layout: post
title: "Eight of Eight, and One in 3573"
date: 2026-12-24
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, fixed-point, navmesh, testing]
series: issue-841-cached-vs-per-loop-direction
---

# Eight of Eight, and One in 3573

One worker in our StarCraft II emulator now stands exactly where SC2 puts it, on every game loop, walking to and from all eight mineral patches. Exactly means the same whole number of 1/4096 tiles, 3573 loops out of 3573. The same worker in the real game, with the physics engine switched on, gets one loop right.

Both numbers are true of the same code base, and the second one took me by surprise.

## The bias that was a multiply

[Two days ago](2026-12-22-mdp01-the-velocity-that-steered-itself.md) the walk was down to a velocity vector that re-aims itself each loop, plus a rounding bias of 7/16 that I described as "just the number that fits". It fitted nearly everything. About one step in a hundred was off by a single unit, and with Claude I spent a night on those: 14784 variants of one idea, 4352 of another, floating point, square-root tables, two fitted constants. All of them close, none of them right.

The clue was in the direction of the misses. On the cases that could tell candidates apart, SC2 was always lower, whether the component was positive or negative. A wrong length would push the two signs in opposite directions. A right shift of a signed number pushes both the same way.

So we stopped looking at the length. I took the file of deciding cases to a second model, and what came back was a multiply done one bit at a time, where the vector loses another low bit after every two bits of the inverse length:

```
q = floor(2^(31+s) / sqrt(n))                      1/length, 17 bits
p = sum over the 1-bits b of q: (t >> k) << (k+b)   k = floor((16 - b) / 2)
result = (p + 2^18) >> 19
```

There is no fitted number in it. It gives 132476 different recorded steps out of 132476. The 7/16 was the average of all those lost bits.

I care about this beyond the last unit. While a model is 99% right, every remaining error can be explained away as rounding, and that hides the errors that are something else.

## The corners were never beside the corner

With rounding gone, whatever was still wrong had to be a real difference. The next one was how a worker gets round a neighbouring patch. We had it steering for a point beside the corner, 0.3125 tiles out. That made nearly every walk right.

SC2 cuts the free ground into triangles between the corners of the footprints, and the worker steers for a point 0.3125 tiles along the triangle *edge*. Where the edge happens to be level, that is the point beside the corner. Where it slopes, it is not.

![The corner point lies on the mesh edge, not beside the corner](images/2026-12-24-corner-point.svg)

What surprised me is that the obstacles are not grown by the worker's radius, which is what the textbooks do and what I had assumed. Of 4739 recorded walks, 4717 are now exact. The other 22 all have several workers in them.

Some of our own recordings turned out to be at fault. The recorder killed the opponent at the start of each game, but SC2 only tells you about units you can see. The enemy base sat in the fog, alive, and around loop 900 our workers began to take slightly different first steps home. How an enemy on the far side of the map does that, I don't know yet. With the map revealed first and the opponent really gone, 68 differing walks became 31 without a change to the emulator.

## One in 3573

Then I asked for the physics document to be checked line by line before going on. Claude ran the one-worker recordings through every way the emulator can be set up, and came back with a table nobody had asked for. On real map terrain, one patch was wrong. With the physics engine on, which is how the game runs, 1 loop of 3573 was right, and the workers were walking into the middle of the patch.

There are two pieces of code that move a worker. `SimulatedWorker` is the one we made exact. `PhysicsEngine` was added on 30 November to move everything by one set of rules, and it did so by copying the worker's formula. The original stayed, behind a flag. From then on the tests ran one and the game ran the other.

![Two copies of the walking rules today, one next](images/2026-12-24-two-movers.svg)

The engine's copy walks all the way to its target. While the target was the edge of the patch, that looked about right. SC2 steers for the *centre* and stops when it touches the outline, so we moved the target to the centre, and only one of the two copies knew about the outline. Every walk test stayed green, because they all ran the copy that did.

My first reaction was that we were undoing known physics. We weren't: the centre is right, and moving the target back would have been the real undoing. The mistake was a refactoring that added the shared version and never removed the private one.

## What comes next

The engine is going to call the exact walk and lose its own. After that the last 22 walks, then gas, then what happens when a worker arrives at a full patch and is sent on to another one that is full too. Army units come later and on purpose: SC2 probably steps a Zealot the same way it steps a Probe, but we have only shown it for the Probe.

I also want the economy numbers to wait. With 12 workers the emulator is about 3% short of SC2, and it would be easy to find a constant that closes the gap. We did that for weeks. Each of those constants fitted, and each one was covering for a wrong rule.
