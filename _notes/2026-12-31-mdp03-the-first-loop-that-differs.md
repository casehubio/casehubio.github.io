---
layout: post
title: "The First Loop That Differs"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, emulation, testing, calibration]
---

# The First Loop That Differs

[Last time](2026-12-31-mdp02-ten-branches-line-by-line.md) I said I expected some embarrassing numbers. We'd only ever judged our StarCraft II workers one walk and one choice at a time, each starting from where the real game had them. The next step was to hand the emulator one loop of a recorded game, take our hands off, and see how long it stays the same game.

With eight workers it never leaves. All eight are sent to the same mineral patch, the emulator plays alone, and every worker stands where SC2's stands on each of the next 799 loops, to 1/4096 of a tile, on both bases. With 16 workers three games out of four hold for 1,099 loops. With 24 and 36 not one does.

![How long each whole game stays equal to SC2](images/2026-12-31-how-long-it-holds.svg)

The emulator gets one more thing from the recording: the order in which SC2 handles its units, which is shuffled on every loop. Without it we'd be measuring two different rolls of the dice.

## Right place, wrong purse

The eight-worker game was perfect and still wrong. Claude had compared positions, then added what each worker carries, and every single delivery differed. We took the minerals off the worker on the loop it touches the nexus. SC2 does it one loop later.

Nobody is out of place because of it, so no position test could have told us. It had been in the accounts all along. With the payment moved, a 12-worker Protoss or Terran opening has SC2's 3,415 minerals at the point where we compare them, for each of the eight random seeds we tried. It used to have 3,425, two deliveries too many.

## Who's next in the queue

The second fault needed a crowd. When a worker finishes at a patch, the one waiting takes over. We let it take over at the moment the first one finished. In SC2 it waits for its own turn within the loop.

That's a difference of nothing at all, unless a third worker lands between those two moments. It looks at the patch to decide whether to stay. We showed it a harvest that had just begun; SC2 shows it a worker still waiting to begin. There are 16 such arrivals in the recordings. SC2 disagreed with us on all 16.

![Three workers inside one loop](images/2026-12-31-inside-one-loop.svg)

The fix removed code. A special case we'd needed for a worker that has arrived but not begun turned out to be this fault seen from the other side.

## What a mistake costs

After the first difference it's another game, and comparing it any further is pointless. That leaves one fault per game, and I wanted to know what all of them cost.

So there's a second way to play. Whoever goes wrong is noted, put where SC2 has it, and the game goes on. Every loop is then judged with everyone else in the right place. Two things can't be repaired afterwards: a landing, because the worker decides something there and then, and which of two workers mines first, because that shows 46 loops later. For those the game is played again from the start, knowing what's coming.

Across 32 games that gives 202 faults, and each one has a name.

![What the 202 faults are](images/2026-12-31-what-the-faults-cost.svg)

One group didn't fit its name. Now and then a worker picked the wrong patch through no fault of its own choice. The answer was in the same loop: another worker, handled earlier, had wrongly been sent to the very patch SC2 was keeping for this one. All six cases we have are of that shape, two in the games and four in short staged scenes. One mistake had been counted as two.

We only found them by asking the recordings whether each name was true. The same question turned up a hole in the check itself. A worker that got an order at an odd moment was filed as "the recording's script told it to", and a worker sent off by our own mistake would have gone into the same drawer, unseen. The drawer has a list on it now. There are eight orders in it, and for each the recording names the worker.

## No longer by feel

I'd been picking the next fault to work on by instinct. Now 68 of the 202 are one question, and it's also the first thing to break in seven of the 14 games that don't hold: how much farther does a patch count when another patch is in the way? We add one tile, because the recordings prove it's at least that. How much SC2 really adds, nobody here knows.

On the bottom base, nothing contradicts a fixed amount for each position. On the top base, 24 of 71 positions do. It's one game with one set of rules, so I don't believe either half of that yet.c
