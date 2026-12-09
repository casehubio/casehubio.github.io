---
layout: post
title: "When Keywords Lie: Replacing Bag-of-Words with NLI Entailment"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, nli, template-matching, intent-normaliser, pre-filter]
---

# When Keywords Lie: Replacing Bag-of-Words with NLI Entailment

The statistical tier in `AdaptiveTemplateRegistry` pre-filters template candidates before structural matching. Until now, that filter was `LemmatisedKeywordFilter.affinity()` — a bag-of-words check that counts how many lemmatized keywords from the template appear in the input. If the overlap ratio exceeds 0.3, the candidate proceeds to structural matching. If not, it's filtered out (unless embedding rescue saves it).

The problem is obvious once you see it: "check my balance" and "check my messages" share the keywords "check" and "my". Both templates score 0.67 affinity against either input. The pre-filter passes both, and structural matching has to disambiguate what the keywords couldn't. When both templates have similar structure, the wrong one can win.

![Pre-filter cascade: keyword affinity vs NLI entailment](images/2026-12-09-nli-prefilter-cascade.svg)

## Entailment as Affinity

NLI (Natural Language Inference) classifies a premise-hypothesis pair into entailment, neutral, or contradiction via softmax. The neocortex `inference-tasks` module already has `NliClassifier` wrapping ONNX models for this. The key insight: template matching IS an entailment question. "Check my balance" entails "checking balance" (probability ~0.99) but contradicts "checking messages" (~0.01). The pre-filter becomes semantically aware.

The implementation is straightforward. At template registration, each pattern is converted to a natural-language hypothesis by replacing `${varName}` with the variable name and stripping bracket notation from optional segments. "Transfer ${amount} to ${account}" becomes "transfer amount to account" — enough for the NLI model to understand the semantic frame.

```java
static String computeHypothesis(String pattern) {
    String h = HYPOTHESIS_VAR.matcher(pattern).replaceAll("$1");
    h = HYPOTHESIS_OPTIONAL.matcher(h).replaceAll("$1");
    return h.trim().replaceAll("\\s+", " ");
}
```

At match time, the input text and each template's hypothesis are classified. If `entailment >= 0.5`, the candidate passes. If not, it drops to the embedding rescue path — same as before, but now the first filter is semantic rather than lexical.

## The Fallback Chain

`NliClassifier` is an optional constructor parameter, same pattern as `DenseEmbedder`. When null, the registry falls back to keyword affinity. When NLI classification throws (model unavailable, input too long), it falls back per-call. The existing embedding rescue path remains as a second fallback when both NLI and keyword affinity reject a candidate.

This matters because ONNX model availability isn't guaranteed in every deployment. The pre-filter cascade is now: NLI entailment → keyword affinity (fallback) → embedding rescue (second fallback) → structural match. Each tier is independently optional.

## What This Changes

The statistical tier was already the most accurate pre-filter — it just couldn't handle semantic similarity. With NLI, the remaining blind spot is templates whose hypotheses are too short for the model to discriminate ("go" vs "stop" — single-word hypotheses might not carry enough signal). Those still depend on keyword affinity or embedding rescue. For anything with a phrase-length pattern, NLI should produce cleaner candidate sets and fewer false structural matches.

The `affinity()` methods on `LemmatisedKeywordFilter` are now deprecated. The `extract()` method stays — keywords are still needed for embedding computation and synonym learning. The filter class isn't going away; its role is just narrowing.
