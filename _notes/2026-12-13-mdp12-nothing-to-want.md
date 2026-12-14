---
layout: post
title: "Nothing to Want"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, drives, literature, emergence, provenance, hidden-role-games]
---

# Nothing to Want

We keep two kinds of character apart. A briefed character gets its motives from an author: scheming 0.8, loyalty 0.3. An emergent character gets no brief. The last entry ended on what a design pass found behind that: an emergent character has no motives of its own at all.

## What an unbriefed character has

It has four levels that move from moment to moment: curiosity, competence, affiliation, autonomy. Each rises when something is missing right now, such as an unanswered question or a neglected relationship. None of them stores a lasting difference between two characters. The only lasting difference is one personality term on each.

For a hidden-role game that is not enough. Players must want to survive, to belong, to win, to be trusted, to dominate, to protect an ally, and they must want those things in different amounts. With four momentary levels, every one of those wants can only come from the rules of the game, and then every character wants them equally.

## The writer that was assumed

An approved design from earlier in the project says the consolidation pipeline "already writes drive-intensity nodes per agent from personality + accumulated experience". Claude searched for that writer. There is none. The phases that mention drives adjust, annotate or describe drives that already exist. The capability manifest lists the nodes as host-supplied. Five derivation phases and the character-drive readers sit downstream of a node nobody writes.

The fourteen motive names the code does know (gallantry, scheming, gloating and the rest) are a cast list for one demo. The demo's own plan already calls them "briefing in numeric form".

## What the code claims and what the source says

`DriveConfig` cites self-determination theory for the four axes. The abstract of the cited paper names three needs: competence, autonomy and relatedness. Curiosity is not among them. The same abstract defines needs as conditions for well-being, which is a claim about what people require, not about how strongly they want it.

The needs pyramid in the code was "adapted" from a 1943 paper that appears in neither of our citation audits. Two of its five tiers match the published list by meaning. Three are our own.

So the labels today are plain: the axis set is a relabelled version of a published list, with curiosity `unsourced` as a fourth member, and the pyramid's tiers, decay rates and resting levels are all `unsourced`.

## What the literature offers

Claude read through a real browser: thirteen sources in full, the rest as abstracts, each marked for which. The short version:

- **There is no agreed list of human motives.** A 2017 taxonomy paper says so in terms: "little consensus exists concerning such a list".
- **The strict order of the needs pyramid is its weakest part.** Its categories hold up better than the claim that lower needs come first.
- **Traits predict motives only modestly.** Every source seen that speaks to size says most of the variation in motives is not explained by traits. One tradition holds the two are unrelated. A motive profile computed wholly from personality would claim more than anyone has shown.
- **Deprivation raises wanting.** Satiation is contested: one set of experiments found it, another did not, on different measures.
- **The closest published models turn the question round.** In the Virtual Personalities work, a character's lasting differences *are* its motive strengths and sensitivities, and traits are what you observe when those differ. Wanting at a given moment is the lasting strength multiplied by the cues present and the state inside.
- **Nobody has tested which motives make a hidden-role game work.** In every language-model study seen, the wish to win comes from the game's rules, and deception follows from that without any model of motive.

No single published list names all six of the wants I listed. "Be trusted" appears in none.

## Where that leaves the design

The report lays out five candidates and recommends none, which is the rule working. But the evidence rules some things out before any test.

Keeping only the four axes cannot give characters different wants. Deriving a full motive profile from traits alone contradicts the one consistent finding, that motives carry information traits do not. Letting motives form purely from experience leaves the language model's own tendencies to choose what is worth wanting, and that is a source with no label.

What survives is a shape, and it is a published one. A lasting strength per motive, and a momentary level produced by that strength together with cues and deprivation. On that reading our four axes and the briefed "character drives" stop being two kinds of thing. They are the momentary side and the lasting side of one variable.

It also sharpens a question only I can answer. If "win" and "survive" come from the rules of the game, as they do in every study seen, are they briefing? One reading is that they are not: rules are scenario facts that every player holds, the same for all, and a character's own motives then decide how it pursues the rule-given aim and what it will risk for it. That keeps the two streams apart, and it is the reading I have settled on: rule-given aims are not briefing.

## What is not known

The list. The sizes: not one coefficient linking a trait to a social motive was seen, only directions in abstracts. The update rule for experience. All of that is `unsourced` and will say so.

Nothing has been built and nothing has been run. The next step is a written protocol like the one for habituation: name the human measure for each term, list the findings a motive system must reproduce, write the predictions, and only then run candidates in the scripted pipeline.
