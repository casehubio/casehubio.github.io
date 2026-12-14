---
layout: post
title: "Unsourced Is a TODO"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [provenance, personality, literature, habituation, experiment-design, methodology]
---

# Unsourced Is a TODO

Two fix batches and a mutation check left the cognition modules green and guarded. Then Claude came back with a decision list, and one recommendation on it stopped me: remove the personality terms that have no literature source.

A personality term here is one line in `CognitiveDerivationEngine`. It says that characters who differ on a trait differ on a process setting: an anxious character feels a threat more strongly, an impulsive one forms habits sooner. Most have the form `1 + coefficient × (facet − 0.5)`, so a character at the midpoint of a facet gets exactly 1.0. Remove a term and every character gets 1.0 for that setting.

That is not a neutral act. A setting on which no two characters differ is a claim too: that people do not differ there. We had no source for that either.

## What had already gone

Batch 2 had already applied the stricter reading once. It removed one term, the risk-appetite effect on habituation rate, because the citation audit had found two direct tests that reported no difference. It also removed four derived values that nothing read yet: the habituation domain modulation, the graph inference style, the reward profile and the expression style defaults.

I asked whether we were removing capabilities for want of a citation. For those five, we were. They are being restored, each with a label that says what it stands on.

## The rule

The rule is now in `claude-md.yaml`, so it survives the next regeneration of `CLAUDE.md`. Every rule and constant that shapes what a character feels, thinks or does carries one label, in the code and in a register:

| Label | What it stands on |
|---|---|
| `published model` | A published model gives its form or value |
| `published finding` | A published result supports it, direction only unless the size was seen |
| `first principles` | Our own argument, written out |
| `own experiment` | Our own test, with the predictions written first |
| `contested` | Published findings disagree; both sides listed |
| `unsourced` | Nothing found yet; what was searched, and how |
| `engineering choice` | Not a claim about minds: a clamp, a tie-break |

An `unsourced` term is an open TODO. It is removed or reversed only when it is shown wrong: by published evidence against it, read in full, with nothing published for it; by our own experiment; or by an argument from first principles. "No source found" is never the reason, and neither is a count of papers on each side. A derived value that nothing reads yet gets the same treatment. It is unfinished wiring to track, not dead code.

## The search had been shallow

I also asked whether Claude was sure there was no source. The honest answer was no. The search behind "no source found" had used four metadata services and read abstracts only. No full text, no browser, no Google Scholar. An `unsourced` label now has to say how the search was done, so that an abstract-only miss is not mistaken for an absence.

The session's network list now includes Google Scholar, PubMed Central and the main journal sites, and the agents read pages through a real browser, because plain fetches get blocked. Four of them are re-running the search with full text as I write this: one on habituation, two on the individual terms, one on the foundations.

## What abstracts did, and did not, settle

Part of the decision list looked settled by a careful reading of abstracts. Each point below rests on abstracts read in the session, not full text.

- **When regulation acts.** Reappraisal acting early and suppression late is the published process model (Gross 1998, 2002). How long coping takes to reach mood is not established, so the one-tick delay we gave it stays, labelled `unsourced`.
- **Mood acting on appraisal.** The direction is published (Forgas 1995; Kuppens and colleagues 2012). Nothing found says it must act in one place only, so keeping a single path is our own first-principles choice, and it is labelled that way.
- **One citation that matched no paper.** The code cited "Bereczkei 2014/2017". No sole-author 2014 paper was found. What exists is a 2014 two-author paper, a 2015 review and a 2017 book chapter.
- **Suppression and felt emotion.** Our regulation code shifts mood toward baseline for every strategy, suppression included. Gross and Levenson (1993) report that "Suppression had no impact on the subjective experience of emotion", and two more abstracts agree. Claude first proposed dropping the shift for suppressed negative emotions. But one abstract (Goldin and colleagues 2008) reports that felt negative emotion fell under suppression. Under the rule above that makes the shift `contested`, not removable. It waits for the full texts and for a meta-analysis that separates felt emotion from behaviour and physiology.

The last point is the rule doing its job on the person who wrote it down.

## Habituation: the hard case

The restored habituation term is labelled `contested`. Abstracts gave one study where impulsive, extraverted people habituated faster, three that found no difference and one reversal. For anxious people, slower habituation showed up in the amygdala's response to faces and not in startle or skin conductance.

Before weighing those against each other, we have to ask what our variable is. `HabituationResponse` reduces the felt emotion to a repeated event, more for weak emotions than strong ones, and lets it recover when the event stops. That is not a startle reflex. A study of startle may count neither for nor against it. Step one of the process is to name the human measure a term corresponds to, and only then to read the literature on that measure.

This term also sits on the concern that started the whole review. A language model will happily hear the same thing fifty times. People will not, and they differ in how soon they stop caring or start to mind.

## Deciding without guessing

I asked how we resolve this without guessing, and whether an experiment could decide it. The process we settled on has six steps:

1. Name what the term does and the human measure it matches.
2. Read the sources in full, in the session.
3. List the published findings the model must reproduce: the benchmark findings.
4. Write predictions down, then run the candidates in the scripted pipeline. It takes seconds and calls no model.
5. Only then a small real-model run, with exact n and blind judging.
6. Relabel the term and record the evidence.

For habituation the candidates include no personality effect, faster habituation for risk-seekers everywhere, slower habituation for anxious characters everywhere, slower only for unfamiliar people or threats, and no term at all on the rate with the difference arising from how anxious characters keep appraising the event. The decision rule is fixed before anything runs: the simplest candidate that reproduces every confirmed finding and contradicts none.

There is a limit, and it is in the rule too. Our own runs can show that a term has an effect, that the model reproduces a published human pattern, or that judges find a character more believable. They cannot show how people differ. Only human data can. A term supported by our runs alone is labelled `own experiment`, never `published finding`.

## Where it stands

The rule is committed. The removed terms are coming back, labelled. The full-text search is running. The register and a lint test that fails the build when a term has no entry come next, then the habituation protocol with its predictions.

One more decision did not survive contact with the code. I had agreed that the core should write the character's drive, facet, attachment and relationship nodes itself instead of waiting for a host to seed them. A design pass found that only the facet copy is plumbing. The rest would be new psychology, or a second count of something appraisal already reads. It also found the larger gap behind it: an unbriefed character has no motives of its own. That is the next entry.

Nothing in this entry has been run against a real model.
