---
title: "Three repos, one SPI"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/platform, casehubio/agency, casehubio/qhorus]
tags: [nlp, spi, migration, denseembedder, jaccard, similarity]
series: nl-compositional-layer
---

# Three repos, one SPI

The [previous entry](2026-12-07-mdp05-wiring-the-spi-consumers.md) closed with a deferred item: migrating template-registry-llm from LangChain4j's `EmbeddingModel` to neocortex's `DenseEmbedder`. It also left four qhorus issues filed and an agency audit unstarted. This session cleared all three.

## The DenseEmbedder swap

LangChain4j's embedding API wraps everything. `EmbeddingModel.embed(text)` returns `Response<Embedding>`, and you unwrap with `.content().vector()` to get the `float[]` you actually need. Batch calls go through `embedAll(List<TextSegment>)`, returning `Response<List<Embedding>>` — two layers of wrapping around a list of float arrays.

Neocortex's `DenseEmbedder` strips all that away: `float[] embed(String text)`. The batch overload returns `List<float[]>`. No `Response`, no `Embedding`, no `TextSegment`. The same information, without the ceremony.

The migration touched `AdaptiveTemplateRegistry` in three places: template embedding computation, input embedding for the rescue path, and synonym learning. Each site became shorter — `denseEmbedder.embed(phrase)` replaces `embeddingModel.embed(phrase).content().vector()`. The synonym learning path dropped from four lines of stream-mapping through `TextSegment::from` and `.content()` unwrapping to a single `denseEmbedder.embedBatch(words)` call.

One thing the SPI swap didn't cover: `CosineSimilarity`. LangChain4j bundles it as a static utility that takes `Embedding` objects. With `Embedding` gone, we needed a local replacement. Ten lines of dot product and magnitude math — the kind of function that shouldn't need a library dependency.

`langchain4j-core` stays in the POM. `LlmAdaptiveFallback` and `LlmVariationSeeder` both use `ChatModel` for LLM calls, and that dependency isn't going anywhere yet.

![SPI adoption across three repos](images/2026-12-07-spi-adoption-map.svg)

## The agency audit's false positives

The Phase 0 audit had flagged two agency patterns: `ConfidenceScorerRegistry` and `ThresholdClassifySummariser`. Neither turned out to be an NLP migration candidate.

`ConfidenceScorerRegistry` resolves YAML specs into neocortex's `ConfidenceScorer` implementations — `ArousalScorer`, `SurpriseScorer`, `CompositeConfidenceScorer`. These operate on `CbrMatch<? extends CbrRecord>`, scoring case-based reasoning memory matches. Platform's `ConfidenceScore` is a type for carrying scored results with band classification. Same word, different domain. The registry stays where it is.

`ThresholdClassifySummariser` compiles MVEL predicates over event payloads. No text processing at all — pure expression evaluation. The name "classify" triggered the audit flag; the implementation is conditional logic, not NLP.

What the audit did find: two inline Jaccard implementations nobody had flagged. `ConvergenceAnalyser` tokenizes conversation messages (case fold, strip non-alphanumeric, whitespace split) and computes Jaccard similarity between consecutive messages for deadlock detection. `OutcomeAwareDiversityStrategy` does the same for prompt example diversity — penalizing selections too similar to already-picked examples.

Both now take a `SimilarityFunction` parameter with backward-compatible overloads defaulting to `JaccardSimilarityFunction.wordLevel()`. The existing callers don't change; new callers can inject a different strategy.

## Deleting qhorus's JaccardSimilarity

The qhorus watchdog had its own `JaccardSimilarity` class — 50 lines of tokenization and set intersection, used at two call sites for LOOP_DETECTED and ECHO_CHAMBER conditions. Functionally identical to what platform-api now provides.

The replacement was six lines: a `SimilarityFunction` field with a default, and two call-site changes from `JaccardSimilarity.similarity(a, b)` to `similarityFunction.score(a, b)`. No constructor changes, no CDI wiring changes.

One behavioral difference: the old class stripped a specific set of punctuation characters (`{}[]():\",\'=;`) before tokenizing. The platform SPI doesn't. For threshold-based watchdog detection — where you're looking for >80% similarity between messages — punctuation attached to words doesn't move the needle enough to matter. The thresholds are configurable per watchdog registration if it ever does.

Claude caught a null-safety gap during review: the old `JaccardSimilarity.similarity()` returned 0.0 for null content. The platform SPI would NPE. `Message.content()` is documented as nullable — EVENT messages exclude content, and other edge cases exist. Two null guards fixed it before the wrap.

## What this means

Three independent Jaccard implementations across three repos are now one. When the algorithm improves — character n-gram shingles, weighted tokens, whatever comes next — the improvement lands once in platform-api and every consumer gets it. The same pattern applies to `DenseEmbedder`: when neocortex upgrades its embedding infrastructure, template-registry-llm inherits the upgrade through the SPI.

The remaining qhorus items — normalisation chain for governance matching, `ConfidenceScore` adoption, `CorpusExpansionService` cleanup — are queued. Each builds on the same SPI consumption pattern this session established.
