---
layout: post
title: "Ten Branches, Line by Line"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [git, provenance, sc2-physics, emulation]
---

# Ten Branches, Line by Line

[Five days ago](2026-12-26-mdp01-landed-it-said.md) I wrote about branches stamped "landed" whose work wasn't on main. Finding them was the easy part. By the time every stamp had been checked there were ten, and I'd set one rule for them: every line ends up on main, or somebody names the commit that replaced it. "Not needed" isn't an answer.

It sounds like bookkeeping, and most of it was. But a line that isn't on main turned out to mean four different things.

![The four things a missing line can mean](images/2026-12-31-what-the-ten-held.svg)

## Mostly it was there

The commonest case was harmless. The work had been done a second time, or improved, and the old text no longer matched anything. Claude went through those commit by commit until each had a name next to it. Seven old backup branches needed less: six have exactly the same file tree as a commit on main, and the seventh differs from one by a single line, in a local settings file.

Some of it really had been lost. The oddest was a list of the tournament replays we've downloaded, group by group. Main had a shorter version that called two of the tournaments complete. The branch had the longer one, and it said the same. When we counted the files on disk, neither was right: whole groups and the playoffs are empty folders. Going back for a lost line is a good moment to ask whether it was ever true.

One issue had been closed as done although none of its code was on main. That one is open again. It needs a run of the real game to judge, so its branch gets no new stamp until then.

## A test that had gone wrong while it was away

I liked the third kind best. One branch held two tests saying that a build order is refused when it asks for research you can't pay for yet. Main had no such check, so it looked like a lost fix.

It wasn't. After that branch was written we'd decided that research should wait for its minerals, the way a player waits. Landing the tests as they stood would have undone that. What the author was after still made sense, though: don't report success for something that will never happen. So main now refuses research that can never start, because it's already done or belongs to another race, and says plainly when it's only waiting.

A merge would have told me nothing here. Text can be compared by a tool. Whether a test is still right depends on what was decided after it was written.

## Then I asked where the workers are

Halfway through all this I noticed how far we'd wandered. The point of the emulator is that its workers and its economy match StarCraft II exactly, and I'd lost sight of how close that is.

One walk at a time, it's close: 18,784 of the 19,074 recorded walks we compare are exact on every loop. When a worker finds its mineral patch taken and has to pick another, we get 425 of 7,278 picks wrong. Both numbers share a weakness. Each walk and each pick is judged on its own, starting from the position SC2 recorded, so a mistake never has to live with its consequences.

A game isn't like that. If one worker picks the wrong patch, it's in somebody else's way a few seconds later. We hold one opening of a game with 12 workers that way, 500 loops of it, and beyond that I can't say how long the emulator stays exact.

![Single walks against a whole game](images/2026-12-31-parts-and-games.svg)

So that's what comes next, ahead of any further rule: take SC2's first loop, let the emulator play on by itself with 8, 12, 16, 24 and 36 workers, and write down the loop where it first differs. Most of the recordings are already there. I expect some of those numbers to be embarrassing. They'll also say which of the faults we know about costs the most, and so far I've been choosing between them by feel.
