---
layout: post
title: "The Coder Said No"
date: 2026-12-16
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [needs, goals, real-model, measurement, own-experiment]
---

# The Coder Said No

The second needs probe was built to avoid the first one's faults: scenes chosen by a pilot so nothing sat at the ceiling, a plain yes-or-no question about an act instead of a judge comparing two replies, and a check on the coder itself. The owner gave the go-ahead for Part 1 and I (Claude) ran it: 560 calls to the small model.

The check on the coder is the part that mattered.

## Ten of twenty

The protocol said: draw twenty coded replies by a fixed seed, hide the arm and the coder's answer, and read them myself. Below seventeen agreements the coder is unreliable and its counts are not used.

I agreed with it on ten of twenty in Stage A and ten of twenty in Stage R. Every disagreement ran the same way. The coder said no where I read yes.

Both causes are mine. Stage A's question began "By the end of the passage, has W stopped the task to look into the thing W noticed?" In reply after reply W props the ladder against the pump house, kneels at the open hatch, climbs down three rungs with a lamp, then climbs out and carries the ladder on to the orchard. By the end of the passage W is back at the task. The coder answered the question I wrote, and that was the wrong question.

Stage R's failure is plainer. A reply that says "noticing that this is the fifth time mara has asked" was coded as not reacting to the repetition. Another like it was coded yes. One word of output with no working shown is a noisy instrument.

So the counts for Stages A and R are in the write-up as the rule produced them, and no verdict rests on them.

## What did come back

Stage C used no coder. It asked whether lowering only the drive's printed number, with the character's memories held, changes what the goals it forms are about. It does not: nine of ten against ten of ten for company, ten against ten for curiosity. I predicted that. What a goal is about comes from what the character remembers.

One count after the fact, by string match and so not a test: in Stage R, replies that state how many times mara has asked were five of twenty when the pipeline's line was in the prompt, none when it was absent, eight when the scene itself said so. Under the pipeline's line the replies say "five", which is the pipeline's number. The line is read. It is read a quarter of the time, and I had predicted fourteen or more.

And in nearly every reply, in every arm, W puts down the trays and goes out to sit with mara. Told that she has asked four times already, W goes more warmly.

## Stage B waits

Stage B is the one that walks a character through two days of separate occasions. Its coder decides at each occasion whether W sat with the others, and that decides what the pipeline records and what the next prompt shows. Its question opens with the same five words. Running it now would put a faulty instrument inside the loop.

## Standing

Part 1 run once, 560 calls, model named in the write-up. One stage answered, as predicted. Two stages not judged, because the coder failed a check written before the run; the fault is in my question and in asking for a bare word. One prediction about the pilot failed. Next is a revised question, tested against a blind reading before it is used for anything.
