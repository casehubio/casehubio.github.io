---
layout: post
title: "Filling the NLP Layer"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, spi, normalisation, similarity, platform-api]
---

# Filling the NLP Layer

The previous session defined the two anchor SPIs for the NLP normalisation engine — `TextNormaliser` and `SimilarityFunction`. This one filled in the layer around them: the composite, the value types, and the first concrete implementations.

The interesting design question was what goes in `platform-api` and what doesn't. The rule is strict: platform-api stays zero-dependency. That rules out anything that needs OpenNLP, embeddings, or external models. But it doesn't rule out pure-Java implementations that are genuinely useful on their own.

`NormalisationChain` was the first piece — a composite `TextNormaliser` that sequences stages, feeding each stage's canonical output forward and accumulating variants from every stage. It's a fifteen-line class, but it changes how consumers think about normalisation. Instead of building monolithic normalisers that do case folding and lemmatisation and synonym expansion in one pass, they compose them: `new NormalisationChain(caseFolding, lemmatiser, synonymExpander)`. Each stage is independently testable. Each stage can be reused across different pipelines.

`CaseFoldingTextNormaliser` went alongside it in platform-api — `Locale.ROOT` case folding, nothing more. Every consumer in the audit uses some form of case folding. Having it as a standalone stage means it's the first link in any `NormalisationChain` without reimplementing it per consumer.

![NLP SPI layer](images/nlp-spi-layer-complete.svg)

`ConfidenceScore` captures the three-tier execution model that emerged from the Phase 0 audit: a score in `[0.0, 1.0]` classified into AUTO_EXECUTE (≥ 0.95), CONFIRM (≥ 0.80), or ESCALATE. The thresholds match the design from life #137 and are configurable via a factory method. What matters isn't the record itself — it's that every scoring function in the platform now returns the same type with the same band semantics. No more scattered threshold constants.

`VariationCorpus` defines the contract for the surface-form-to-canonical-intent mapping that underpins runtime learning. An LLM generates candidate variations at design time; the runtime adds more as matches are confirmed. The SPI is four methods: `lookup`, `register`, `variationsOf`, `size`. Implementations come later — this session just locked the contract.

The two implementations that need external dependencies landed in their own modules. `LemmaTextNormaliser` wraps the existing OpenNLP infrastructure in `template-registry-nlp-svo` — it takes an `NlpTokenizer`, extracts lemmas, and joins them as the canonical form. When lemmatisation changes the text, the lowercased original becomes a variant. `JaccardSimilarityFunction` implements word-level and character n-gram Jaccard coefficient — `|A ∩ B| / |A ∪ B|` over shingle sets.

Six types in one session. The SPIs and value types are stable — they're contracts, and their tests verify the contract, not an implementation. The implementations are thin wrappers over well-understood algorithms. The layer is now thick enough for the migration work in the queue: the nlp-svo and template-registry-llm consumers can start adopting these shared types instead of their own private implementations.
