---
layout: post
title: "What the Document Knew"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, documentation, testing, calibration, emulation]
---

# What the Document Knew

Our document on how StarCraft II moves its workers had grown to 378 KB. It's the first thing anybody reads before touching the emulator, me and Claude included, and a line near the top of the project's instructions says to accept what it calls "measured" and not work it out again.

That's a good rule as long as the document is right. So we went through it and the documents around it sentence by sentence, 1558 claims in all, and asked of each one: what turns red if this is false?

683 of them had something wrong. Some were false, some out of date or said twice, and for some the honest answer to the question was "nothing".

## Stale is worse than missing

If a fact is missing you go and find it out. If it's stale, you build on it.

Most of ours had gone stale for one reason. For weeks we recorded SC2 with an opponent alive somewhere on the map, and it turned out that this alone changes the ways our workers take. We threw those recordings out as evidence and made new ones. The sentences that had been counted on the old ones stayed where they were, looking just as sure of themselves as the rest.

A test had the same problem. It compared the length of a worker's walk with 2.92 tiles, a number from the old recordings. Counted again without an opponent it's 2.928, so nothing dramatic, but nobody could have known that before counting.

My favourite is six walks we had listed as SC2 changing its mind about a worker on its way. SC2 hadn't. Our own recorder had sent that worker somewhere else, one step after it dropped its minerals.

## Four places for a sentence

We didn't want to tidy up and be back here in a month. So a sentence about SC2 can now end up in one of four places.

![A claim goes to a check, to the list of failed ideas, to a list of untested findings or to history](images/2026-12-29-where-a-sentence-ends-up.svg)

The third one is the one I'd recommend to anybody. It has 25 rows at the moment, and each says what we believe, why no test holds it, and what it would take. A MULE's standing time is in there, because it was fitted to one total. Writing "we don't know this" next to the things you do know feels like a step back, but it's what makes the rest worth trusting.

The second saves the most time. In the list of ideas that failed for the path finder, 15 carry the note that they were tried *twice*. Somebody had the idea, it didn't work, it was written down in the middle of a long log, and later the same idea looked fresh again. Now they're rows in one table, and most of them are also code that can be run against the recordings of today, so if an idea was thrown out unfairly we'll see it.

## A test for the pointers

A document full of "see this test" and "see section 15b" rots in its own way: somebody renames the test. So there's a small script in the build that looks up every test, file, setting, commit, section and quoted heading those documents name, and fails when one leads nowhere.

It can't tell whether a sentence is true, and it says so in its first lines. What it does is keep the road open from the sentence to the test that can.

The main document is down to 125 KB, and the path finder and the failed ideas have files of their own. Everything we took out is kept word for word, with the reason it left, because now and then the reason is what you need.

What I don't know is how long it'll stay this way. The checks hold numbers and pointers. They don't stop anybody from writing a new sure-sounding sentence with nothing behind it, and I've written a few of those myself.
