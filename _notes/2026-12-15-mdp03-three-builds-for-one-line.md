---
layout: post
title: "Three Builds for One Line"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, goals, prompt, experiment, predictions]
---

# Three Builds for One Line

After the tables went, a want had two lines in a character's goal list. One was the seeded goal, fixed at 0.25 for ever. The other appeared when the drive climbed high enough for the host to put words to it. The job was to make that one line, and to make it move. It took three builds. Two of them failed the predictions we had pushed before writing any code.

## The plan

Print the drive's own level on the seeded goal's line. When a proposal for that drive appears, let the proposal be the line and drop the seeded phrase. Same number either side of the switch, so nothing jumps.

A simpler idea was ruled out before anything ran. Just hide the seeded line once a proposal shows up, and the independent character's affiliation would print 0.25, then 0.22, at a tick where its level had gone up. The numbers to show that were already in the record from the day before.

Ten predictions, pushed. Then the build.

## First build

It failed for affiliation and passed for everything else.

The scripted model forms a goal of its own in these runs, about one particular person, and that goal is tagged with the affiliation drive. The build treated anything tagged with a drive as the want's line. So the wish to find out where things stand with Sam stood in for wanting company in general, and the general want had no line at all. A host that registers an aim for a drive did the same thing to that drive.

The mistake was in the predictions, not just the code. I had written "the want's line" as if every line with a drive's name on it were the same kind of thing. A particular goal that serves a want is not the want. It prints its own number.

We had written the rule for this in advance: if any prediction fails on the real code, revert and report. Claude reverted it.

## Second build

The changed design got its own section before it was built: a line may take the want's place only if it prints the same quantity, the drive's level. That is right. Then one sentence said which list in the code holds exactly those proposals, and that sentence was wrong. The list also holds goals deduced from beliefs. The model's goal about Sam is one of those. The second build failed in exactly the cells the first had.

This is the kind of error the project has a rule against in citations and had not thought to guard in its own notes: a confident statement about what the code does, written from memory of having read near it.

## Third build

The rule did not change. The build stopped trusting a list and compared what would be printed: the seeded line gives way only to a line that shows the same number for the same drive. The test class was not touched between builds. Everything held, on four pairs of words and both ways of assembling the pipeline.

A collaborative character's affiliation line now reads 0.13, 0.14, 0.19, and then the host's wording takes over at 0.28. An independent character whose affiliation is at zero has a line that says so. Before, a want at zero simply vanished from the list.

## What it costs

Comparing printed numbers means a coincidence can take the line for a tick. A proposal held over while the level moves will print beside the seeded line, two lines again; that did not happen in the script, so it is untested. And a quiet want now sorts to the bottom of the list, under the things a character was told it likes.

## Standing

Scripted runs, no model calls. Three builds, two recorded as failures with their numbers. Nothing here shows that a model reads the number, or does anything different because of it. That has not been tested at all.
