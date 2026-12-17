---
layout: post
title: "The Road That Never Moves"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, goals, drives, personality, experiment, provenance]
---

# The Road That Never Moves

The last entry ended with a word reaching a want twice and no decision on which road to close. I had an argument for which. Today the argument was run, and it survived, though two of the things I predicted on the way were wrong.

## Two roads, written down first

A character's disposition reaches its wants in two places. Every tick, a term adds a constant to the drive level: collaborative pushes affiliation up, independent pushes it down. And once, at seeding, a table turns the same word into a number on a goal: 0.7 for one, 0.3 for the other. That number is never touched again.

The argument was first-principles. A want that never changes with what happens is not a want in any useful sense; it is a label. If one road has to go, it should be the one that cannot move. We wrote four repairs to try in test scope, five predictions and a rule for choosing, and pushed them before running anything.

While that ran I found the per-tick term had no entry in the provenance register at all. It has five now, all marked unsourced, none searched. It was the road we were proposing to keep, and nobody had ever written down where it came from.

## What I got wrong

I expected that setting the per-tick term to zero would leave exactly one road. It left two.

The same disposition word also sets a character's resting mood, and mood is a term in every drive level. So with the personality term at zero, the collaborative character's affiliation still ran ahead of the independent one's, by a few hundredths, every tick. For autonomy the mood path runs the other way: the character described as directed feels less in control, and low control raises the autonomy drive, so they proposed an autonomy goal a tick earlier than the character described as autonomous.

Is that the trait acting twice, or the trait acting once on mood and mood acting on the want? I do not know, and the prediction was written as "at most one road", so it is recorded as failed. It did not change the outcome. Zeroing the term fails anyway, because the fixed seeded number is still there, still different, still not moving.

The second miss was smaller and more useful. Flattening the seeded number worked for three pairs of words and failed for one. The character described as directed derives an autonomy strength of 0.2, the seeder has a cut-off at 0.3, and so that character gets no autonomy goal at all. There was no number to flatten. The cut-off is the same table deciding whether the line exists, so it goes with the table or the repair is half done.

## What held

Under today's code both roads were seen acting on affiliation, curiosity and autonomy. It is not one want's oddity.

With the seeded number flat, the only thing that differs between two characters one word apart is a level that moves. That passed where the cut-off was not in play. A third repair, one line per want fed by the level, passed everywhere, but it needs wiring that does not exist and leaves a character with no seeded goal with no line. It is written down as a design, not chosen.

So the tables go. Not yet: what a seeded goal carries once they are gone is its own question. The run used 0.5, which was a stand-in. A middle value is also a claim.

## Two things nobody was looking for

The two roads do not agree on vocabulary. One scores the low poles as "cautious" and "guided". The other reads "conservative" and "directed". A character given the second pair gets a per-tick term of exactly zero, where the first pair would give minus one.

And they do not agree on competence. One road reads it from how strictly a character follows rules. The other reads it from appetite for risk. Two characters can differ on one road and be identical on the other.

Neither is fixed. Both are in the record.

## Standing

Scripted runs, no model calls, 21 tests. Nothing removed from shipped code today. Save and restore were checked for one want on one assembly path. Nothing here says anything about people.
