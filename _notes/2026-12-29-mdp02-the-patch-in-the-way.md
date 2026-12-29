---
layout: post
title: "The Patch in the Way"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, economy, calibration, emulation]
series: issue-903-share-out-workers-over-patches
---

# The Patch in the Way

A worker walks up to a mineral patch, finds somebody else mining there and has to pick another one. In the simplest case we have on record, one worker mining, one arriving and the other patches unused, our emulator picked a different patch from StarCraft II in 1355 of 2920 arrivals.

[Last time](2026-12-29-mdp01-nobody-locks-the-patch.md) I suspected that part of that was our own reading. It was two thirds of it.

## We couldn't see the harvests

SC2 ranks a patch that was mined a moment ago last. Our test knew that rule, but the recordings have gaps in their rows, and a harvest that finished inside a gap was invisible to it. So the emulator was sent to patches that SC2 knew had just been used, and we counted the difference against the emulator.

The files did say who had been mining and when they landed, in a block nobody read. Cargo comes 46 loops after landing, so Claude and I could date every hidden harvest. That took 1355 down to 460 without touching a line of the emulator.

It's not the first time the fault was in how we read SC2 and not in how we copied it. I now look there first.

## What counts as in the way

The 460 that were left had a pattern. SC2 prefers a patch it can walk to in a straight line over one that's equally far but hidden behind another patch. We had that rule, with two mistakes in it.

We never let the patch the worker is standing at count as an obstacle. It seemed obvious: you're standing at it. SC2 makes no such exception. And we took any line that crosses a patch for blocked, while SC2 lets a line through when it leaves one patch straight into the one it's heading for. What matters is whether the line comes out onto open ground on the way.

![Where the worker lands decides which patches are in line](images/2026-12-29-the-patch-in-the-way.svg)

Those are real positions. Land 0.28 tiles lower and the line to C comes out of A just beside C, by 0.07 of a tile. SC2 then goes to D, on the other side.

I like this rule because it replaced an exception with nothing. There's no special case for the own patch any more. Where it decides between two equally near patches, SC2 follows it 315 times out of 315. With two workers on the map, all 168 choices now agree.

## Right for the wrong reason

Across all recordings the new rule fixed 326 choices and broke 25.

We have a gate against exactly that: no change may make a choice wrong that was right. It's a good gate. It would also have kept a rule we could show to be false, because the false one happened to give the right answer 25 times. I decided the rule goes in. What we're after is SC2's behaviour, and that has to come from rules proven on SC2's own recordings, not from protecting a score. The 25 are listed by name, so nobody has to rediscover them.

Sixteen of them hang on something we don't know: how much farther a blocked patch counts. We add one tile, which is the least it can be, and I'd call that a placeholder and not a finding. All 266 choices still wrong in the simplest case hang on it too.

I had written those off, because on one of the map's two bases SC2 changes its answer during a game at the very same position. A second Claude, reviewing the work cold, asked about the other base. There it never does: 46 positions we can check, not one contradiction. So 62 of the 266 may well have a rule behind them, and I'd nearly filed them under unknowable.

The other nine are more interesting. In each of them two workers are sent away on the same loop, and SC2 seems to give one of them its second choice, as if the first had already been spoken for. If that holds up, the choice isn't made worker by worker at all, and the crowded cases with 24 and 36 workers are where it would show.
