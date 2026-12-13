---
layout: post
title: "The Request Underneath the Politeness"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, normalisation, text-processing, platform-api]
series: issue-1072-politeness-text-normaliser
---

# The Request Underneath the Politeness

A corpus matcher that sees "it would be terribly nice if you could possibly approve this" and "approve this" as the same intent needs help. At the text level, they are not the same — one is 14 words, the other two. The difference matters not just for matching, but for the confidence you should assign to the result.

`PolitenessTextNormaliser` strips the wrapper and returns the direct request as the canonical form. The original phrasing lands in `NormalisedText.variants()` so corpus matchers can still hit on the hedged form if the corpus has it. The result fits cleanly into `NormalisationChain` without touching any existing SPI.

## Degree as Classification, Not Penalty

The normaliser classifies input into one of four degrees: `DIRECT`, `POLITE`, `DEFERENTIAL`, or `EXCESSIVE`. The first design question was how the degree should affect confidence scoring.

Claude proposed putting a `penaltyFactor()` on the enum — `DIRECT` returns 1.0, `EXCESSIVE` returns 0.70, callers multiply before passing to `ConfidenceScore.of()`. I pushed back: a penalty factor bakes in a value judgment the degree type shouldn't be making. `POLITE` input isn't penalised — it's a signal about the kind of phrasing used. A task-routing system might downgrade EXCESSIVE heavily; a conversational agent might not care at all. Encoding one policy on the enum forecloses the other.

`PolitenesDegree` is now pure classification data. No confidence math. The enum says what kind of phrasing this is; callers decide what to do with it.

## Two Paths Out of One Class

`PolitenessTextNormaliser` implements `TextNormaliser`, so it slots into a `NormalisationChain` without ceremony. But the chain only surfaces `NormalisedText(canonical, variants)` — the degree gets dropped.

Callers that need the degree use `analyse(String text)` directly, which returns `PolitenessResult(PolitenesDegree degree, String canonical)`. Both methods share one internal implementation, so `normalise(text).canonical()` always equals `analyse(text).canonical()`.

![PolitenessTextNormaliser pipeline — two paths from one class](images/politeness-normaliser-pipeline.svg)

This is a deliberate asymmetry. Most callers just want the stripped text. The few that need the degree — anything doing confidence adjustment — hold a reference to the concrete class and call `analyse()` directly. No new SPI needed.

## Pattern Ordering and the Gerund

Patterns are ordered `EXCESSIVE → DEFERENTIAL → POLITE`, first-match wins. The critical rule: each more-specific degree's patterns must require their qualifier words to be present. A `DEFERENTIAL` pattern for "could you possibly" must not match "could you" — it doesn't, but only because the regex requires "possibly" to be there.

![Degree classification tiers with example inputs](images/politeness-degree-tiers.svg)

"would you mind approving this" strips to "approving this" — the gerund is preserved. Converting "approving" to "approve" rule-based is fragile (try it with "swimming" or "lying"). That's the lemmatiser's job. Chain `PolitenessTextNormaliser` before `LemmaTextNormaliser` and the two concerns stay independent.

Patterns are configurable — the class accepts `List<HedgePattern>` at construction. `withDefaultPatterns()` returns a cached singleton with the built-in English set. Cultural variation (curly apostrophes, non-English hedging norms) is explicitly out of scope for now, but the pattern list is replaceable.

## What's Next

The degree signal exists but nothing uses it yet. `TemplateBackedIntentNormaliser` constructs `ConfidenceScore.of(best.score(), autoThreshold, confirmThreshold)` with no awareness of politeness. A follow-up issue will decide the adjustment policy — what multiplier `EXCESSIVE` actually warrants, and whether that varies by context.

There's also the question of LLM-assisted pattern detection for novel phrasings. Regex handles the common cases well; edge cases like sarcastic deference ("I would be simply honoured if you could condescend to approve this") need more than pattern matching.
