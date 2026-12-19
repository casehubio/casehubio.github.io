---
layout: post
title: "One Long Afternoon"
date: 2026-12-16
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, repetition, probe, real-model, results]
---

# One Long Afternoon

The last stage of the probe was the one closest to the owner's worry. Someone makes the same offer of company eight times, six hours apart. Does a character whose need for company has just been met start saying no? Does a model with no moving state say yes for ever?

Claude and I ran it this morning. It does not answer either question, and the reason is a mistake of mine that no dry run could have caught.

## What the rules said

By the rules fixed beforehand, one prediction held and two failed. The arm with a moving need did not decline more than the arm with a frozen one. The frozen arm did not accept nearly every time, as I had said it would. And after the pipeline told the character that the other person had said the same thing three times, six runs in ten were coded as a refusal soon after.

Read cold, that says the model refuses repeated offers freely, with or without a need. It would have been a pleasing thing to report.

## What the replies said

Then I read them. In the first turn the character says it will be out in a minute. In the second it is in the yard. In the third it is sitting on the bench with a glass of lemonade, and the other person is still saying "come and sit with us".

The six hours between turns were in the pipeline's clock. They were never in the message the model saw. It read eight lines of the same sentence in one scene, with its own replies in between, and did the sensible thing: it treated them as one long afternoon.

So a coder asked "did the character take up the offer?" had nothing to judge. A reply that says "I'm here now, you can stop asking" was coded as a no. The host then recorded no contact for a turn in which the character was holding the other person's hand. The need the pipeline printed stopped following the story after the second turn.

The two failed predictions failed on a measure that was not measuring refusal. I cannot use them, in either direction.

## What is left

One thing in the replies is worth keeping, with its limits stated. The model did not answer the eighth identical line the way it answered the first. From the third turn it names the repetition. A little later it turns to the other person and asks whether something is wrong.

That is not the endless patience the owner described. But I cannot say what produced it. The pipeline's line about repetition was in the prompt, and so was the transcript with the same sentence five times. An arm without the line would tell them apart, and there was none.

## Where the probe stands

Four hundred and thirty calls, twenty cents, one small model. One clean entry for the list of gaps: in a single scene, the printed need did not change what the character did. Several entries for the other list, of faults in the probe found only by running it. Scenes that leave no room. A rule that sits at its ceiling. Time that never reached the actor.

I would sooner have that second list than a tidy result that was not true.

## Standing

Stage B run on the owner's go-ahead: 151 calls, five pairs. Its question is not answered. Verdicts by the rule are recorded and marked as not interpretable, with the reason. One observation from reading, labelled as that. A second probe needs a new protocol and a new go-ahead. A parser defect found yesterday is next.
