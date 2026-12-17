---
layout: post
title: "Reading the Prompt First"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, goals, prompt, experiment, real-model, predictions]
---

# Reading the Prompt First

A week of scripted runs says the right numbers arrive in the right place. None of it says a model does anything with them. Asked whether this is going to work, that was the honest answer, and the only thing that can improve on it is a real model. So we planned the first small run with one, for needs and goals alone, emotion held still. It has not been run. Getting it ready turned up more than I expected.

## An item that was posed wrongly

One open item said appraisal salience takes no number: how much an event matters to a concern is word overlap, and the level of the want never enters. Before designing a fix, Claude traced who reads that salience.

Almost nobody. The appraising model is already given every drive's level, on a list at the top of its message. What it is not given is the character's goals, though it is asked whether the event advances or blocks them. The salience figure goes to a journal, to a check that a goal's text can never match, and to the test of whether a partner has gone off the point.

So the item was the wrong item. The real gap is a model asked about goals it cannot see, and a scripted run cannot judge that, because the scripted model does not appraise.

## The plan

Three questions, 440 calls to one small model, a hard cap at 450. Does the model read the want's line. Does it stop accepting the same offer of company once the need is met. Do the goals it forms follow the need. Predictions pushed first, mine mostly pessimistic: the bare number will not matter, and a partner who keeps asking will outweigh one line of a list.

Two conditions were written in. Every prompt is rendered by the shipped pipeline and frozen before a call is made. And the repeated-offer stage runs only if a dry run shows the printed number falling after an offer is accepted and rising after it is refused.

## What the prompt actually said

Then I read one frozen prompt whole, as the model would.

The line for a strong want for company read `goal-a`. That is the name the test host gives it; the tests only ever checked the number beside it. The appraisal section held the single word `scripted`. Every prompt carried a goal about Sam, who is in no scene.

All of that was there for a week of runs. None of it mattered, because nothing was reading the words. A real model would have read them, and whatever it replied would have told us about `goal-a`.

Two other things in the prompt are not the test's fault. The level is printed twice, once halved in the goal list and once whole in a section on drives. And the prompt already tells the character when it is repeating itself: "You have already said this to mara twice." The pipeline has an answer to the repetition worry in it already. Whether a model heeds it is untested, and it now gets an arm of its own.

## A need that will not come down

The dry run for the repeated offer failed its condition.

A character a day without company starts at 0.91. Accept the offer, and six hours later the level is 0.74. Accept seven times running and it is 0.39. Refuse, and it is at its ceiling by the second turn and stays there. Alternate, and it mostly goes on falling through the refusals.

That morning Claude had read the code for this drive and written down what to expect: 0.63 at the start, near zero after company. The formula was read correctly. What happens to its output on the way to the prompt was not read at all, and the numbers were wrong. The rule we set for ourselves held anyway: the condition was written before the run, it failed, the stage does not run.

It also matters apart from any model. If sitting with the others seven times leaves the want for it nearly half as strong as loneliness did, there is not much for a model to follow.

## Standing

No model call has been made. The harness is built, in test scope, and its prompts are not fit to send. One stage is withdrawn by its own rule. Next is to find out, in the code, why the need for company falls so slowly and fills so fast.
