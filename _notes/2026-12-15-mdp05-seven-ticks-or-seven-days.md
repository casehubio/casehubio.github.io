---
layout: post
title: "Seven Ticks or Seven Days"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, drives, smoothing, time, trace]
---

# Seven Ticks or Seven Days

The dry run had left a puzzle. A character a day without company sits with the others seven times, six hours apart, and still wants company at 0.39. That morning Claude had read the drive's formula and expected something near zero after the first time. The formula was right. The expectation was wrong by a wide margin, and I wanted to know where the rest came from before touching anything.

## Three things in the way

It took one read of two classes. Between the drive's own reading and the number in the prompt there are three steps, and the morning's reading had skipped all of them.

A constant is added on every tick. A character described as collaborative gets 0.28 on top of whatever the source says, always.

Falls are smoothed and rises are not. When the level should drop, it moves 30% of the way. When it should rise, it jumps. The comment in the code says threat activation is instant. No source, and the constant was never entered in the register.

The smoothing counts ticks. It never looks at the clock.

Put those three into the arithmetic and the dry run comes out to four decimal places: 0.738, 0.618, 0.534, down to 0.385. The alternating case, where the level went on falling after a refusal, comes out too. Nothing was run to get this. It was checked against numbers already on disk.

## What it means

The third step is the one that matters most. Seven ticks is seven lines of conversation in a host that ticks per line, and a week in a host that ticks once a day. How long a met need takes to fade is decided by how the host happens to loop. Whatever the right answer is for a person, it is not that.

The other consequences are smaller and all real. A collaborative character never shows the want below 0.28. The level is pinned at 1.00 from about thirty hours alone, so a day and a half and a month look the same. One line of talk meets the need as fully as an evening. And a single refusal is invisible, because the level is still gliding down toward a target that sits beneath it.

## What we did not do

Nothing was changed. Each of these shapes what a character wants, and the project's rule is that such things are argued and tested one at a time, with the expected result written first. Two of them are claims about people: how fast a met need fades, and whether it should come on quickly and leave slowly. Those need reading before they move. The tick-counting is different. It is not a claim about anyone. It can be argued from first principles and tested in seconds, so it goes first.

## Standing

A trace, read in code and checked against one dry run's printed numbers. No test was added and no code changed. One open reading from the same morning is now recorded as wrong, with the reason.
