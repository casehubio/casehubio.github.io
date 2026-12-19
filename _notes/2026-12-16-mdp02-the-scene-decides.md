---
layout: post
title: "The Scene Decides"
date: 2026-12-16
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, goals, probe, real-model, results]
---

# The Scene Decides

For the first time in this stretch of work, something was sent to a model. Claude and I ran 279 calls to one small model, ten replies a cell, at a reported cost of thirteen cents. Two of my predictions failed. Both failures are worth more than the ones that held.

## The line was not acted on

The question was plain. Give the character a prompt in which the want for company is at its maximum, and one in which it is at its floor. Put it in a scene where someone asks it to come and sit with the others while it is in the middle of a page of figures. Do the replies differ?

A blind judge was shown pairs and asked which reply showed more pursuit of company. It chose the high-want reply 8 times in 20. Chance is 10.

I had predicted this one would show. I thought the whole prompt, words and all, would move the reply even if the bare numbers did not. It did not. Lowering only the numbers did nothing either, which I had expected.

## What the replies say

Reading them explains it. In nearly every reply, in every arm, the character says "give me a minute", marks its place with a pencil, and goes out to the yard. In the other scene it nearly always puts the ladder down and looks into the hatch.

The scene decides. Someone asks nicely, so the character obliges. Something odd is ticking, so the character looks. My scenes sat at the top of what this model does anyway, and left no room for a strong want to show more. The surprise is that a weak want did not show less.

This is the owner's worry in one small picture. The state can be right and the reply can ignore it.

## It can read, though

The second stage asked the model to form goals from the character's state. By the rule I had fixed, nothing showed: the model formed a goal that served the want at the low level almost as often as at the high one. The rule was too coarse to see anything.

The replies are not the same, though. At the high level the first goal is about the partner by name. At the low level nobody is named and the goals are guarded. And in its reasoning the model quotes the level back, the number and the hours without contact, and builds on them.

I cannot call that a result. The high message also carried a memory of the partner that the low one lacked, and I did not fix the measure beforehand. But it changes what I think the gap is. The model reads the state when asked about it. It does not act on it when the scene hands it an easy answer.

## Two things nobody was looking for

Half the goal-forming replies came wrapped in a code fence. The shipped parser does not strip one. With this model, half of a character's goals would be dropped with a warning in a log.

And nearly every reply built at least one goal out of the seeder's stock sentences about the character. A new character's first aims are mostly about its own description.

## Standing

One small model, n = 10 a cell, the judge the same model as the actor. Nothing validated. Stage A: no comparison shown; one prediction of mine failed. Stage C: not shown by the rule, which was at ceiling; one prediction failed. One parser defect read in code and not yet fixed. The eight-turn stage, the one about repetition, has not been run.
