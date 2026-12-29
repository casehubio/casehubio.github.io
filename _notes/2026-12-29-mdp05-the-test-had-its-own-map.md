---
layout: post
title: "The Test Had Its Own Map"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [testing, sc2-physics, emulation]
---

# The Test Had Its Own Map

We have a test that replays thousands of recorded StarCraft II walks through our emulator and compares every step. If a worker ends up 1/4096 of a tile from where SC2 had it, that's a difference and we hear about it.

So Claude and I tried moving a mineral patch in the game by exactly that much, 1/4096 of a tile to the right. Nothing turned red.

There's an easy explanation for that. Perhaps no recorded walk comes close enough to the limit for such a small shift to matter. Claude wrote it down that way, as an open gap: the recordings don't tell us. It sounded careful, and it was wrong.

A second Claude, reading the change cold, counted instead. With the patch 1/4096 to the right, 20 walks brake on the wrong step and 22 end on the wrong one. The recordings knew all along.

The test wasn't looking. It had its own little table of where the patches and the nexus stand, and it set the workers off from that. We'd moved the patch in the game, and the test went on using its own map, where everything was still in place.

![Before, the test set workers off from its own table. Now the game sets them off, and the test only compares.](images/2026-12-29-the-test-had-its-own-map.svg)

The fix was mostly deletion. The table no longer decides where a walk leads, and the game sets off every replayed worker itself. Move a patch now and it goes red.

What bothers me is how reasonable the wrong answer looked. "No data" is a respectable thing to write down, and nobody argues with it. Yet it was a claim about SC2 made from a test that never asked the question.

Git did the same to us that evening. Claude told me everything was committed, and `git status` agreed. The one file that mattered, the notes for the next session, matched an ignore rule, so git had left it out without a word.

Both times we took silence for a yes. I now want to see a check fail once before I believe it, and I already know the next one to try: another test, the one for braking, still carries a map of its own.
