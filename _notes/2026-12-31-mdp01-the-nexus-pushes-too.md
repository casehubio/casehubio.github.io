---
layout: post
title: "The Nexus Pushes Too"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, emulation, path-finding]
---

# The Nexus Pushes Too

Make 24 probes in StarCraft II at once, send them all to mine, and 23 of them start exactly the way our emulator says they will. They speed up by 40 fixed-point units a loop and head for their patch. One doesn't. It starts slower, and it goes straight up first.

I'd moved that recording into the repo so its test runs anywhere. That's what showed the wrong walk. A single slow start doesn't cost much minerals, and it would be easy to call it noise. But the emulator's whole point is to match SC2 loop for loop, so one walk being wrong means we don't know the rule yet.

## Pushed apart? No

Claude's first idea was that the probes, all made on one loop, push each other apart before they're sent. That would have been a new mechanism, and I didn't like it. Mining workers in SC2 walk through each other. We recorded the same game again, this time starting the moment the probes are made, and the idea died on its own. Not one probe moves between being made and being sent.

So the question was what's special about that one probe's spot. It stood exactly 1024 fp, a quarter of a tile, right of the nexus's flat side.

## The nexus is a footprint like any other

We already knew the rule for patches. A worker on its way somewhere is kept 1024 fp off every patch that isn't its target. A step that would end nearer gets pushed back out to the line. Beside a flat side, the coordinate across simply becomes 1024. We'd never applied that rule to the nexus, because the walks we'd studied were mostly the trip home, and on the trip home the nexus is the target.

![A probe held on the 1024 fp line beside the nexus's flat side, pushed back out on loops 111 to 113.](images/2026-12-31-the-nexus-pushes-too.svg)

On the way out to a patch, the nexus is just another footprint in the way. The probe's steps on loops 111, 112 and 113 each end inside the line and are pushed back onto it, to x = 521216, exactly 10240 + 1024 fp from the nexus centre. That's the slow start: its sideways movement is eaten by the push, so only the upward part is left.

Two more recordings with other seeds settled it. On the top base, seed 3 has a probe in the same spot, and it does the same thing. Seed 2 started on the bottom base, and no probe stood in that spot. And of 2,055,916 recorded positions of workers not carrying minerals, none is nearer than 1024 fp to the nexus. A rule nobody ever breaks is about as clean as evidence gets.

The nexus is an octagon, not a box. Its four flat sides push now, each alone, the same way a patch's side does. The four slanted ones would push too, I'd guess. But no recorded worker comes near one, so the emulator leaves them out and the docs say it's undecided. A new rule earns its place only with a recorded case. The fix went into the Python path finder first, where ideas are cheap to try, then into the game. The tests that compare every recorded loop lost no exact walk, and the three wrong loops became exact.

## Three tests that put a unit where SC2 can't

Before landing it, I ran everything, and three tests went red. Each of them put a unit inside the nexus:
- One started random walks anywhere on the map, nexus included.
- One laid a row of test patches straight through it.
- The third wasn't a test at all: the emulator drops a MULE at the centre of the Orbital Command.

SC2 never has a unit standing inside a building, so the push had nothing to say about that case. It pushed the unit onto the nearest side's line, the inside one, and kept it there.

The MULE is the interesting one. Its economy case matched SC2 to 5 minerals, 3560 against 3555. With the push it dropped to 2885, because the MULE never got out. Now it lands on the town hall's edge and makes 3510. That's further from SC2, but it no longer depends on walking out through a wall. The old 3560 was right for the wrong reason. Worse, the MULE's 66-loop mining time had been fitted to that very total, so that number is suspect now too. Where SC2 actually lands a MULE isn't in any of our recordings, so it's an issue waiting for one.

## The walk that's still open

Holding that recording showed seven other wrong walks, and six of them belong to faults we already have names for. The seventh is a probe walking from one patch to another around a corner. SC2 lets go of its corner point 1024.18 fp away and heads for the target. Our model keeps the point, because the rule for letting go is "nearer than 1024".

I tried three ideas and all three failed:

- Let go at a rounded 1024 too. That fixes this walk and breaks three exact ones.
- Measure from where the step ended before the push. That changes nothing, because another rule (search for a new path if the line to the point isn't clear) fires first.
- Move that test ahead of the search again. Again nothing, because the new search from SC2's position hands back the same corner point.

Then I wrote the case up so another model, without our context, could take a look. Gemini's suggestion was a good one. SC2 does everything in 20.12 fixed point, so maybe it squares each coordinate and shifts right by 12 before adding, the way a fixed-point `LengthSquared` would. For this walk, (429, 930) gives 44 + 211 = 255, below 256, so SC2 lets go even though the true distance is just over 1024. A rule like that would hold everywhere, which is what I want.

The recordings said no. There are exactly five loops, in about 19,000 recorded walks, where the 1024 limit decides anything:

![The five loops on the 1024 limit: SC2 keeps four points and lets go of one, and no distance parts them.](images/2026-12-31-five-loops-on-the-limit.svg)

SC2 keeps a point 1024.056 fp away and one 1023.936 fp away, and both give 255 under that formula, the same as the one it lets go of. Wired into the path finder, the formula fixes our walk and breaks six exact ones. Our own failures have the same shape: no form of the distance alone separates "lets go at 1024.178" from "keeps at 1024.056".

One thing does separate them, and it's what came up next when I took the result back. Of the five, only ours was pushed on that loop. The two kept points at 1024.056 and 1024.129 come after plain steps. The 1023.936 one is the first loop of a walk, with no step before it. The fifth is undecided, because our model already gets that walk wrong there.

That's one case, so it's a lead, not a rule. But it's the right kind of lead. There are two open faults where SC2 lets go of a corner point early, covering about fifty walks between them. If those workers were pushed on the loop where SC2 lets go, then "after a pushed step, the last point is let go of" explains all fifty plus this one, and it falls out of the push we already have. If they weren't, the idea goes into the dead-ends list like the other four, with its numbers, so nobody tries it again.
