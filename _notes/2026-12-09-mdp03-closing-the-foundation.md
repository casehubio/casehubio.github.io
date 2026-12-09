---
layout: post
title: "Closing the Foundation: ConfidenceScore and VariationCorpus Land the Last Migrations"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, confidence-score, variation-corpus, migration, normalisation-engine]
---

# Closing the Foundation: ConfidenceScore and VariationCorpus Land the Last Migrations

Two migrations close out the IntentNormaliser Phase 1–2 foundation. Both target `AdaptiveTemplateRegistry` — the same class, the same matching cascade, but two different concerns: how confidence flows through the pipeline, and where learned variations are stored.

## The Confidence That Never Was

The LLM fallback tier in `AdaptiveTemplateRegistry` classifies inputs that the regex and NLP tiers miss. The LLM returns a confidence score — 0.95, 0.85, 0.5, whatever it thinks. But `AdaptiveTemplateRegistry` threw that number away. Every LLM-classified match got hardcoded to score 0.9:

```java
return new TemplateMatch.Matched(
        namespaceName, matched.templateName(), -1,
        matched.fields(), 0.9, ns.version());  // always 0.9
```

The score 0.9 was an arbitrary placeholder. It sat below 1.0 (regex matches) so downstream code could distinguish LLM matches from structural ones. But it meant the `ConfidenceScore` constructed by `TemplateBackedIntentNormaliser` — the thing that decides whether to auto-execute, confirm, or escalate — was always CONFIRM band. An LLM match with 0.95 confidence and one with 0.5 confidence looked identical downstream.

The fix passes the actual LLM confidence through the pipeline. `TemplateMatch.Matched` now carries the real number. `TemplateBackedIntentNormaliser` constructs `ConfidenceScore.of(score, autoThreshold, confirmThreshold)` with configurable thresholds. And the variation auto-registration decision — previously `matched.confidence() >= confidenceThreshold` with a raw double — now uses `ConfidenceScore.band() != ESCALATE`.

The cache had the same problem. `ClassificationCache.Entry.toTemplateMatch()` also hardcoded 0.9, so the first match of a novel input returned the real confidence but every subsequent cache hit reverted to 0.9. One line fix: `matched.confidence()` instead of `0.9`.

![Confidence pipeline before and after](images/confidence-pipeline-before-after.svg)

## VariationStore Is Dead, Long Live VariationCorpus

The second migration replaces `VariationStore` — an internal API in `template-registry-api` — with the shared `VariationCorpus` SPI in `platform-api`. The old interface was namespace-scoped with `save(namespace, templateName, pattern)` and `loadAll(namespace)`. It worked, but it was a proprietary contract that nothing else in the platform could use.

`VariationCorpus` stores canonical-to-variation mappings: `register("vote", Set.of("I'm in favour of this ${subject}"))`. Each namespace gets its own corpus instance through `VariationCorpusRegistry`. Learned synonyms — previously volatile in-memory maps that vanished on restart — now persist through a separate `namespace:synonyms` corpus.

The lifecycle semantics needed care. `deregister()` removes the corpus from the registry (the namespace is gone). But `replaceOrRegister()` — which fires every time a variation is learned and the namespace is recompiled — cannot remove the corpus, because the variation save happens immediately after. We clear corpus contents instead, keeping the corpus registered so the save can find it.

`VariationStore` is deprecated. `NoOpVariationStore` and `JpaVariationStore` stay for backward compatibility until consumers are migrated.

## Nine Issues, Two Phases, Done

The IntentNormaliser normalisation engine now has its full Phase 1–2 foundation: SPI types, the template-backed implementation, the learning loop (confirmation, promotion, collision detection, calibration), and the three gap migrations (NLI pre-filter, ConfidenceScore thresholds, VariationCorpus). Nine issues, all on branch.

Phases 3 and 4 are designed but not built. Phase 3 — composition promotion — teaches the system to recognise compound intents and promote them to first-class atoms. Phase 4 — cross-repo integration — wires `IntentNormaliser` into life, agency, and governance. Both start with a design pass; the building blocks are in place.
