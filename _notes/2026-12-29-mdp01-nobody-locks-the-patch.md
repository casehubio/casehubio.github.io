---
layout: post
title: "Nobody Locks the Patch"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, economy, calibration, emulation]
series: issue-924-leave-on-sc2s-loop
---

# Nobody Locks the Patch

Our emulator held a mineral patch closed for 22 game loops after a worker had left it, against anyone who wasn't already queuing there. StarCraft II does nothing of the kind. The number was there because it made the income come out right.

It came to light once the walking was good enough. Claude and I had just moved the [path finder](2026-12-27-mdp01-walks-it-wasnt-made-from.md) from a script into the emulator, which took the wrong walks from 171 to 68 out of 9804. With that in place I could look at a real opening, twelve workers on their way to the minerals, and see something odd. Seven of the twelve did exactly what SC2's workers do, one loop later.

One loop is about a twenty-second of a second. It matters because workers react to each other. Somebody who arrives a loop late finds a patch taken that was free, goes elsewhere, and from there on it's a different game.

## Free while somebody still stands there

There were two faults. A worker sent on to another patch lost a loop before its first step, which was easy to put right.

The other one was the lock. In SC2 a patch is free on the very loop its miner gets the cargo. That miner stands there for another 8 loops, and the next worker is already mining beside it. Ours made a queuing worker wait out those 8 loops, and one that had only just arrived another 22.

![When a worker that has just arrived may start, in the emulator before and in StarCraft II](images/2026-12-29-handover-with-and-without-lock.svg)

Of 13244 recorded harvests, 13243 fit that rule. The odd one is a loop late, and I don't know why.

With both faults gone, 16 of 24 opening workers across two bases stand exactly where SC2 has them on each of the first 500 loops. Before, none did.

## What the lock was hiding

Then the totals. This is what each base had mined at the end of the same recorded runs, compared with SC2:

| Workers | With the lock | Without it |
|---|---|---|
| 12 | 1.3% too little | 0.6% too little |
| 23 | 9.2% too little | 6.1% too much |
| 31 | 13.3% too little | 4.6% too much |

Closer, but on the other side. So something else lets crowded workers earn too much, and the lock had been pulling against it all along. Two wrong things, partly cancelling out.

It's tempting to put half of the lock back and enjoy better numbers. We'd lose the only sign that the second fault exists.

## My score had a lucky number in it

The 16 of 24 needs a footnote. Two of those workers reach the first patch on the same loop, and only one free patch is left. The emulator handles its workers in shuffled order, so chance decides which of them moves on. SC2 went the same way in every launch we recorded.

![Two workers land together, and the seed decides who leaves](images/2026-12-29-two-land-together.svg)

The seed we always use happens to pick the right one. With 57 out of 100 seeds it's the other worker, and the score is 13. I'd been about to compare changes by a number that a different seed could move by three workers.

What's left at the opening is mostly a question of choice: a worker finds its patch taken, and which one does it try next? The smallest version has one worker mining, one arriving and seven patches unused. We differ from SC2 on almost half of those recordings. Part of it may be our own reading again, since they don't show what was mined just before. That's where I'd start.
