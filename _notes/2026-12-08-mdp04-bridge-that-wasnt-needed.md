---
layout: post
title: "The Bridge That Wasn't Needed (and the Two That Were)"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/neocortex, casehubio/life, casehubio/connectors]
tags: [nlp, spi, normalisation, similarity, platform, audit]
---

# The Bridge That Wasn't Needed (and the Two That Were)

The NLP normalisation SPIs landed in platform weeks ago — `TextNormaliser`, `SimilarityFunction`, `ConfidenceScore`, `NormalisationChain`, `VariationCorpus`. Platform, agency, and qhorus already consume them. The last three repos in the migration plan — neocortex, life, connectors — needed auditing: does each repo's NLP code overlap with platform's shared types, or is it genuinely different?

The interesting finding was how few of the suspected overlaps turned out to be real.

## The confidence scorer that wasn't a confidence score

The issue asked whether neocortex's `ConfidenceScorer` duplicates platform's `ConfidenceScore`. Same word, completely different domain. `ConfidenceScorer` is a `@FunctionalInterface` that computes confidence from CBR memory matches — it takes `(CbrMatch, Instant)` and returns a double, scoring how important a memory is based on arousal and surprise. `ConfidenceScore` is a record that carries a scored result with an action-tier band — AUTO_EXECUTE, CONFIRM, ESCALATE. One computes, the other carries. They share a word, not a concern.

`QueryExpander` and `NliClassifier` were the same story. QueryExpander reformulates retrieval queries — HyDE, step-back prompting, multi-query fan-out. It operates at the query level. `TextNormaliser` operates at the token level. Different abstraction entirely. `NliClassifier` returns a three-way probability distribution over entailment/neutral/contradiction — not a confidence score with a band. No natural mapping to `ConfidenceScore`.

## The two that were genuine

What did overlap was `TermNormalizer` and `TextSimilarity` — two SPIs the Phase 0 audit had already flagged but nobody had consolidated yet.

`TermNormalizer` in knowledge-pipeline-api: `ExpandedTerm normalize(String term, String domain)`. Platform's `TextNormaliser`: `NormalisedText normalise(String text)`. Their return types are structurally identical — `ExpandedTerm(String canonical, Set<String> variants)` and `NormalisedText(String canonical, Set<String> variants)`. Same record shape, same contract. The only difference is `TermNormalizer` takes a `domain` parameter that WordNet uses to filter synsets by lexical category.

The bridge: `TermNormalizer extends TextNormaliser` with a default method that delegates `normalise(text)` to `normalize(text, "general")`. "General" maps to WordNet's broadest noun categories — the right default for domain-agnostic usage. All three implementations (WordNet, Stemming, Phonetic) become `TextNormaliser` implementations with zero code changes. Callers that need domain-aware normalisation keep using `TermNormalizer` directly.

![SPI bridge pattern](images/2026-12-08-spi-bridge-pattern.svg)

`TextSimilarity` was simpler. It already does Jaccard w-shingling with optional semantic cosine. Making it `implements SimilarityFunction` and adding a `score(a, b)` that normalises both inputs before delegating to `similarity()` was the whole change.

## Voice pipeline — genuinely isolated

Connectors' voice NLP was the one I expected to find overlap in. It didn't. The `TextFilter` SPI is a destructive correction pipeline — `String apply(text)` with a `destructiveness()` ordering. Filler removal strips words. Grammar correction rewrites content. Punctuation restoration adds characters. These are content transformations, not normalisation. `TextNormaliser` produces a canonical form with variants — it doesn't remove fillers or fix grammar.

`TranscriptNormaliser` is three lines of regex in a static utility. The speaker embedding cosine in `CosineDistanceSpeakerRegistry` operates on `float[]` vectors, not `String` pairs. `SimilarityFunction` doesn't apply.

The Phase 0 audit called these "speech-specific." The deep audit confirmed it.

## Life — designs updated, not code

Life's NLP work is designed but not built. The confidence calibration design in #137 maps directly to `ConfidenceScore` — its three tiers (95%+, 80-95%, <80%) are exactly `ConfidenceBand.AUTO_EXECUTE`, `CONFIRM`, `ESCALATE` with the default thresholds. I posted alignment comments on both design issues and filed implementation follow-ups (#155, #156) so the SPI dependency is captured before anyone starts building.

## What this means

The NLP normalisation migration across all six repos is now complete. Platform owns the shared SPIs. Neocortex's domain-specific SPIs bridge to them where there's genuine overlap and stay independent where there isn't. The bridge pattern — `extends` with a default method — turned out to be the right tool: backward-compatible, zero implementation changes, and callers that don't need the domain parameter never see it.
