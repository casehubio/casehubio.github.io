---
layout: post
title: "The Fifty-First Time"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [habituation, literature, experiment-design, provenance, methodology]
---

# The Fifty-First Time

I had asked how we settle what personality does to habituation without guessing, and whether literature and our own tests could decide it together. The answer turned out to have an order to it. Before asking what personality does to the rate, we had to ask whether the rate itself was right. It was not.

## What the model did

When the same event reaches a character again, `HabituationResponse` reduces the emotion it causes. The share lost at each repetition was `rate × (1 − intensity)`. A weak emotion faded fast. A strong one faded slowly, and an emotion at full intensity never faded at all. The rate came from personality, with 0.2 as the neutral value.

The comment beside it cited the classic habituation papers. Claude read the 2009 revision of those in full. The property the code leaned on says that a weak *stimulus* habituates faster than a strong one, and it is about reflexes. Our variable is the strength of a *felt emotion*. That is a different measure, and step one of our process says a source about a different measure counts neither for nor against a term.

## The measure that matches

The matching human measure is rated feeling to the same thing shown again and again. One recent paper measures exactly that (Yartsev, John and Ayduk, 2026; full text and supplement read). People saw the same picture ten times in a row and rated how it made them feel after each showing. There were two studies, with 104 and 239 people. On a 0 to 30 scale, ratings of negative pictures fell by 0.45 and 0.25 points per showing, and of positive pictures by 0.63 and 0.37.

A second paper (Mutschler and colleagues, 2016; full text read) played the same clip of a crying infant thirty times, a minute apart, to 102 women. Rated unpleasantness did not fall. Irritation rose.

## Rules first, then arithmetic

The protocol went into the repository before the results. It lists the benchmark findings, five candidate laws, the decision rule, and a section that says plainly what was already known when the rules were written. I wanted that last section because some arithmetic had already been done, and a rule written after a peek is not a blind test and should not be read as one.

The rule: calibrate a candidate on one study and make it predict the other, in both directions. It passes when all four predicted slopes land within two standard errors of the published ones.

| Candidate | Predictions inside, of 4 |
|---|---|
| The current law, one rate | 0 |
| The current law, a rate for each valence | 0 |
| A fixed share lost per repetition, one rate | 1 |
| A fixed amount lost per repetition, per valence | 0 |
| **A fixed share lost per repetition, one constant for negative and one for positive emotion** | **4** |

At its neutral rate the current law was 3.8 to 16 standard errors too steep against the four published slopes.

The winning constants are small. A negative emotion loses 1.7% of its force per repetition and a positive one 4%. At the tenth identical occurrence in quick succession a negative emotion keeps 86% of its force. Under the old law an emotion of middling strength kept 39%.

## The part that pointed the wrong way

The supplement to the first study has an analysis the main paper does not. Pictures that drew the strongest first reaction lost the most per showing. Our law said the strongest reactions lose the least. That analysis is exploratory, and sorting by the first rating flatters the effect, so the rule uses it for direction only. Direction is enough: the term has the sign backwards on the one measure that matches it.

## One line that looked like a failure

One robustness check came back with three of four inside. Claude looked before reporting. The check had spread the first ratings out as a bell curve cut off at the ends of the scale, and cutting it moved the mean: 22.7 where the paper reports 24.8. The protocol asks for a spread with the published mean. Redone that way, all four are inside. The first computation is in the results as it ran, with the reason next to it, and with what it does show: one of the four predictions sits close to the edge of its band.

That matters for how much to believe. The two studies disagree with each other by a factor of 1.37 on the negative constant. These are two studies from one laboratory with one kind of picture. The constants are those studies' numbers under three linking assumptions. They are not a law of human emotion.

## What did not get decided

Personality. Not one study was found that relates sensation seeking, impulsivity, perseveration or perfectionism to habituation of rated feeling. The paper's anxiety result is about recent symptoms and momentary state, which the authors themselves set apart from trait. So every personality term on the rate stays as it is, labelled `contested` or `unsourced`, and keeps its present size relative to neutral. A model run of ours cannot relabel them. It cannot show how people differ.

The same paper may hold the answer. Its supplement lists what was collected with the ratings: the Big Five, and the behavioural inhibition and activation scales. The authors say the data are open. The link is missing from the open-access copy and the journal page would not load from the session. If I can get the link, trait by repetition by valence can be tested on exactly the right measure, with human data.

Spacing is open too. At one event a minute, people did not habituate at all and got more irritated. The new law leaves 61% after thirty; the old one left 5% of an emotion of middling strength. Both miss. That one belongs to the recovery rule and to a mechanism we do not have: annoyance that grows at a repeated unpleasant event when nobody in particular is to blame.

## Why this is the right way round

This review started from one worry: a language model will hear the same thing fifty times and answer as patiently as the first. The old law made that worse where it mattered. It let the emotion a repeated remark causes fall to about a quarter of its strength within a dozen repetitions. People do not work like that. The measured fading is slow, and for unpleasant things spaced out over half an hour there may be none.

The law has not changed in the code yet. The next step runs the real appraisal step with a scripted appraisal, no model calls, and checks that the pipeline computes what the formulas say before and after the change. Everything above is arithmetic on published numbers. Nothing here has been run against a real model.
