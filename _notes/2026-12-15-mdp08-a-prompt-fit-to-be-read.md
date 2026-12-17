---
layout: post
title: "A Prompt Fit to Be Read"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, goals, probe, prompts, predictions]
---

# A Prompt Fit to Be Read

A week of scripted runs has been about numbers. Does the level rise, does it fall, does the line print half of it. For that, the words in the prompt did not matter, and nobody looked at them. The first time I read one as a model would, the strongest want in the list was called `goal-a`.

This entry is about building a host whose prompts can be sent to a model without embarrassment. Claude and I did it in one sitting. Nothing was sent.

## What was in the way

Three things in the old prompt were the test script talking, not the character. The goal was a placeholder name. The appraisal section held the single word `scripted`. And there was a goal about a person called Sam who is not in the story.

Each had a reason. A test that checks arithmetic wants names it can match exactly. But a model asked to act on `goal-a` tells you nothing about needs.

## The choices

I wrote the choices down first, with what I expected the prompts to contain.

The largest one is to have no goal mapper at all. No shipped code builds one. The scripts added it. Without it, the line for a want is the one the seeder writes for a character made from a profile and no memories. That is the case the owner allowed for such lines, and the probe's character is exactly that. It also means I should say plainly what the probe will test: whether a model reads the number on a dispositional line. Not whether it acts on a goal it formed.

The other choices take things away. The scripted appraisal says nothing, so the pipeline prints what it builds itself, which for a neutral event turned out to be no section at all. The scripted goal-forming reply is empty.

## What reading found

The predictions held, and reading still found two things I had not listed. The curiosity prompt said the character was curious about `find-3` and `find-4`. A memory read `talk of alpha and bravo`. My list of placeholder strings had been written from the one prompt I had already read.

So the events got plain words. The partner talks about the week's work in the garden. The things the character comes on are a ledger, some unlabelled jars, a path behind a wall. I predicted the numbers would not move, and they did not, to four places. Nothing in the pipeline had been reading those words.

## What the shipped prompt says of itself

With the script out of the way, what is left is the pipeline's own voice, and some of it is odd. A new character's memories hold one sentence seven times. The level is printed twice, once whole and once halved. The prompt tells the character it has said the same thing twice, which is true, because the script's character only has one reply.

None of that was changed. It is listed.

## Standing

Scripted runs, no model calls. A probe host built in test scope; no shipped code touched. Ten predictions written before the code, all held; two artefacts found by reading that the predictions did not name, and removed. The probe is a set of readable prompts, not yet a protocol. The arms, the sizes and the predictions for a real model are next, and then the owner decides whether anything is sent.
