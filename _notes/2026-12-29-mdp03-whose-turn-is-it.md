---
layout: post
title: "Whose Turn Is It"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, determinism, calibration, emulation]
---

# Whose Turn Is It

I have two recordings of StarCraft II in which eleven workers stand on exactly the same spots, carrying the same orders, on the same game loop. One of them reaches a mineral patch and finds it taken. In the first recording it goes off to the right. In the second it goes left.

If you're building an emulator that has to match SC2 worker by worker, that's bad news. Either the game tosses a coin, or there's something in it we can't see.

[Two entries ago](2026-12-29-mdp01-nobody-locks-the-patch.md) I had a small version of the same problem: two workers land together, and a random seed in our emulator decides which one moves on. I'd put that down to our own shuffling. Now SC2 was doing it too.

## The worker that was already done

Here's the scene, with the positions from the recordings.

![One worker lands at a taken patch and goes to a different patch in each recording](images/2026-12-29-one-place-two-answers.svg)

The worker in question lands at the taken patch in the middle. The patch on its left is nearer than the one on its right, and it has two workers at it: one that is about to finish, and one waiting for it. So whether the left patch is any good depends on whether that first worker is done *yet*. And it finishes on this very loop.

A game doesn't move all its units at once. It goes through a list, one unit after another. If the miner's turn comes before our worker's, it has finished, there's one left at the patch, and our worker goes there. If our worker's turn comes first, it still sees two, and goes right.

Claude and I checked the list SC2 hands out with every observation. In the second recording the miner stands before our worker, in the first behind it.

## Counting three wrong readings against the right one

One pretty case proves little, so we asked the same of every arrival at a taken patch where we have SC2's list, 7196 of them. Those the list names before the arriving worker are seen as they are now, those behind it as they were one loop earlier. Does that explain whether SC2's worker stays or leaves?

![Decisions left unexplained by each reading of the same recordings](images/2026-12-29-four-readings.svg)

Take the row of the recording at face value, as we had always done, and 165 decisions make no sense. Read everybody one loop earlier and it's 302. The bar I like best is the third: read the list backwards and it's 430, worse than not using it at all. So the list isn't just an order of display. It's the order of the work.

With each worker seen at its own turn 21 are left, and 20 of those are one oddity we already knew about, workers that leave a patch early when another one is completely empty.

## Exceptions that weren't

The part I enjoyed most is what we could throw away.

We had one rule for a miner with exactly 25 loops to go, because SC2 stayed or left there without any pattern. It isn't a case of its own. Whoever comes before the miner sees 26 and leaves, whoever comes after sees 25 and stays.

When there's no patch worth going to, SC2 sends the worker to the one with the fewest others. That had 29 counterexamples, and they had cost me some confidence in the rule. All 29 were our reading, and it now holds 1091 times out of 1091.

And there was a rule that a worker never goes to a patch with more workers than its own. We'd taken it from older recordings and it had sat in the emulator for nearly two weeks. There are 8 arrivals where it makes any difference. SC2 goes to the forbidden patch in all 8. It's gone.

In the emulator, decisions to stay or leave that differ from SC2 went from 696 to 22, out of about 12500. Another 72 can't be judged, because the recording doesn't tell us enough, and I'd rather have them counted as unknown than quietly as right.

## The coin has a seed

So where does the list come from? It's new on every loop, and the way it changes is almost childishly simple.

![How the list changes from one loop to the next](images/2026-12-29-the-shuffle.svg)

SC2 walks through the old list and for each unit it either moves it to the front or leaves it be. We could check 204426 loops and every one fits. Half of the units get moved, 49.99% to be exact, which looks like a coin toss for each.

I had a vague memory that you can set SC2's random seed, and you can. Three launches with the same seed gave the same game, position by position, on all 3411 loops we recorded. A different seed was a different game from the very first loop.

That gave me a bad moment, because we had more than 800 recordings and hadn't written down a seed for any of them. It turns out SC2 had. It saves a replay of every game, and a replay can only work if it holds the seed. We got 857 of 864 back that way, and the four we recorded once more came out the same in every row.

What we can't do yet is toss the coin ourselves. With a recorded list the emulator follows SC2, without one it still shuffles in its own way. If we find out which generator SC2 uses and how it starts from the seed, a whole class of "not known" goes away, and we could foretell an opening instead of only following it. There are millions of tosses on disk to test an idea against. That should be enough to recognise a generator, if it's one of the usual ones.
