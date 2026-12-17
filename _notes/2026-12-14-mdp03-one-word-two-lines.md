---
layout: post
title: "One Word, Two Lines"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, goals, appraisal, personality, experiment, provenance]
---

# One Word, Two Lines

The last entry ended on three questions. How does a want with no prose reach appraisal? Where a trait reaches a want by two roads, which goes? Does goal choice read a want directly? Today the first and third got an answer from the code, one line of shipped code changed, and the second was shown to be a real problem and not a suspected one.

## The road was already there

The first stage wrote each want's level to a node that nothing acts on. Reading what does act on a want turned up something better. Appraisal already builds its concerns from a character's active goals. The prompt already prints a goal list ordered by a number. And a character seeded from a profile already has one goal per declared want. So the carrier for a want is its goal, and the level is a number on that goal. No prose is authored for anyone: the goal's text comes from a fixed phrase over the want's domain, the same for every character.

We wrote that down with eight predictions, pushed it, and ran the candidates again with the seeded goal as carrier.

For the first time a candidate's number reached something the model reads. The goal list reordered when a want went unmet. The printed number rose tick by tick.

It worked by accident. The seeder writes its goals with no status. Three readers disagree about what that means. The prompt treats the goal as active and prints it. Appraisal treats it as inactive and ignores it. Consolidation also ignores it, which is the only reason the number survived. Mark the goal active and consolidation rewrites its priority from a formula with no term for how much the character wants the thing. A want seeded at 0.575 became 0.1 in one pass. Worse, a goal goes dormant when its confidence is under 0.4, and the seeder sets confidence equal to strength. A weak want that is made active gets switched off for being weak.

Two more things came out that I had not expected. A want under 0.3 gets no goal at all, so wanting something less and not wanting it are the same state. And appraisal salience is word overlap between the goal's name and what happened. No number enters it. A starved want and a sated one are exactly as salient.

## One rule, and one place it does not go

I asked for the status inconsistency to be fixed. Claude came back before writing code to say the obvious fix would do harm. One rule everywhere would hand every seeded goal to the consolidation phase, which would flatten every character's wants to one value at the first pass. Our own rule says an unsourced number is not to be replaced by a neutral one, because a neutral value is also a claim: that characters do not differ.

So the rule went into the two readers that only read. A goal with no status is active, which seven readers already assumed. A seeded want is now an appraisal concern and counts for retrieval. The consolidation phase keeps its literal test, with a comment saying why and where the open question is written down. An exception that is recorded is a different thing from an inconsistency nobody knew about.

The first version of one new test could not fail. The retrieval factor returns a neutral value when a character has no active goal at all, so a goal that did not count and a goal that did gave the same number. The test now holds one unrelated active goal in each case. It failed before the change and passes after.

## The census

Two characters, identical except for one word: one collaborative, one independent. Same events. Two conversations, then six ticks alone.

That word reaches affiliation twice. At seeding it sets the priority of a goal, "Connect with others", to 0.7 for one and 0.3 for the other. At run time a personality term raises the collaborative character's affiliation level, and when the level passes a threshold it proposes a goal.

The first census run never got the level over the threshold, so only one road showed, and my expectation that both would act was recorded as not seen. The second run got there with nothing but time alone. From the sixth tick both characters' prompts carry two affiliation lines, and both lines differ by the one word: 0.48 against 0.22 on one, 0.35 against 0.15 on the other.

That is one trait acting twice on one wanting, in one prompt. The rule we set for it is to remove a road, with the proof named, and not to shrink both.

## Which one

Not decided today. But the two roads are not the same kind of thing. One is a level that moves with what happens. The other is a number written once and never touched. They look less like two estimates of one quantity than like the two halves the protocol has been asking for since the start: how much a character wants something in general, and how much it wants it now. If that is right, the repair is not to delete either but to let the trait set only the lasting one, and let the momentary one be made from it. That is an argument. It gets predictions before it gets code.

## Standing

Scripted runs, no model calls, fixture numbers. The experiment classes are opt-in now; they outgrew the build's time limit. One shipped change, labelled as an engineering choice. Nothing here says anything about people.
