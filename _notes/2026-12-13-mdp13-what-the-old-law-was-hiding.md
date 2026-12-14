---
layout: post
title: "What the Old Law Was Hiding"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [habituation, coping, isolation, provenance, emergence, testing]
---

# What the Old Law Was Hiding

Two entries ago the habituation law lost on paper: against published human slopes it was 3.8 to 16 standard errors too steep, and one replacement predicted the held-out study. Today the replacement went into the code. The change itself is a few lines. What it exposed is the subject of this entry.

## The law

A repeated event now loses a fixed share of its response each time: 1.7% for an unpleasant event, 4% for a pleasant one, scaled by the character's own rate. The old law took a larger share the weaker the response already was, so a response collapsed once it started to fall.

Before the change Claude wrote down what the pipeline should then show. It showed it. Felt intensity matches the arithmetic to nine decimal places on both assembly paths, all four slopes sit inside the published bands, pleasant falls faster than unpleasant, and a bold character habituates three times as fast as a conservative one through the real derivation path.

One prediction had already failed and stays failed. Joy at a partner's repeated act falls too fast, because boredom lowers it a second time after habituation has lowered it once. We recorded it and tuned nothing.

## Seven tests that were about the old law

Seven scenario tests broke. Claude did not re-pin them. Each was sorted by what it actually claimed.

Four claimed a number: the fiftieth insult is felt at under 0.02. That number was the old law's own output. The published data shows a fall of one to three per cent of the scale per repetition; nothing we have read supports near zero by fifty. Those tests now assert the fall, and compare the value against the law's formula computed in the test.

The other three were real changes in behaviour, and they are the interesting part.

## An insult that stays an insult

Under the old law the fiftieth insult was felt at 0.5% of the first. Under the new one it is felt at 44%. For a project whose stated enemy is the model's endless patience, this is the single most direct change so far: a character who is insulted fifty times is still insulted.

That had a consequence nobody planned. On the host path, ordinary regulation handles the first three insults. From the fourth on the felt response is strong enough that a coping episode takes it. A test that counted regulation log entries saw 3 where it expected 50, and looked like a bug. The trace says otherwise: every insult is handled exactly once, by one mechanism or the other. The test now says that.

The last two tests were about irritation. They asserted that an irritable character feels at least half of its extra irritation. Under the old law that held because the reproach wore off so fast that standing irritation became a floor under what was felt. Under the new law the reproach never falls to the floor in fifty insults, so irritation only acts as a gain, worth about 0.010. The old size claim was the floor's own magnitude. We kept it for wherever the floor binds, which in this run is nowhere, and assert direction and "never below the floor" everywhere. No new number was invented to make it pass.

The old law was hiding three things: that coping would take over a sustained provocation, that irritation's floor only mattered because everything else had drained away, and that four of our tests were testing the law against itself.

## Whose is it

A separate audit found 28 paths by which one character's private content could reach another in a shared tenant, 18 of them live by default. A goal with no owner was everyone's goal. An imported memory with no owner showed up in anyone's profile. Curiosity built questions from every node in the tenant. For a hidden-role game this is fatal: a traitor's private aim in a faithful's prompt.

I decided the rule: content with no owner is visible to nobody, and content everyone may see must say so. Aims the rules of a game give every player are not briefing; the host registers them per player or marks them public.

Claude fixed the live paths test-first, with a two-agent test that checks none of one character's goal, memory or node text appears in the other's prompt. Several older tests asserted the opposite rule in their names (`…includesSharedGoalsWithoutAgentId`); those were changed on purpose and listed. Five paths remain open, one of them live. Hosts now have work to do: anything they seed without an owner or the public marker goes silently invisible.

## The register exists

The provenance rule has named a register and a build check since it was written. Neither existed until today. The register now has 247 entries. 175 are unsourced, 78 of those not yet searched at all. 44 have a published direction, and only two of those have a published size: the two habituation shares. 22 are contested. The build fails when a term has no entry or a comment and the register disagree; on its first run it caught eight such disagreements.

That count is the honest state of the model. Most of what makes two characters differ is still our own design.

## What is not shown

No real model has been run. The benchmark is one paper, two studies. The same law still misses a study with one repetition a minute. The recovery half-life has no source. Everything above was measured in a scripted pipeline, which shows the code does what the arithmetic says and nothing about how a character comes across.
