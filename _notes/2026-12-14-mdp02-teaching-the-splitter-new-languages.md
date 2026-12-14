---
layout: post
title: "Teaching the Splitter New Languages"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, i18n, spi, decomposition]
---

# Teaching the Splitter New Languages

The syntactic clause splitter we built for compositional utterance decomposition speaks only English. Five hardcoded regex patterns — "and", "then", "after that", "and then", ", and" — and nothing else. For a foundation-tier platform consumed by applications in multiple languages, that's a problem with an obvious shape: the splitting algorithm is universal, but the conjunction vocabulary isn't.

The interesting question wasn't *whether* to make it extensible — that was given. It was *where the language selection axis lives*. I spent a few minutes considering three options before realising the answer was already in the codebase. `TemplateNamespace` carries a `language` field, defaulting to `"en"`. Every namespace already declares what language its intents are written in. The splitter just never looked at it.

![ConjunctionVocabulary SPI architecture](images/2026-12-14-conjunction-vocabulary-spi.svg)

That made the design fall out naturally. A `ConjunctionVocabulary` SPI in `platform-api` — pure Java, zero dependencies — declares a language tag and an ordered list of conjunction patterns with their composition modes. The splitter discovers all implementations via CDI at startup, compiles the regexes once, and indexes them by language. At split time, it looks up the vocabulary for the namespace's language. If none exists, `Optional.empty()` — the utterance falls through to the LLM tier, which handles multi-language implicitly. The syntactic tier is an optimisation, not a gate.

```java
public interface ConjunctionVocabulary {
    String language();
    List<ConjunctionEntry> conjunctions();

    record ConjunctionEntry(String pattern, CompositionMode mode) {}
}
```

The SPI lives in `platform-api` because downstream repos need to provide vocabularies without depending on `intent-normaliser`. `EnglishConjunctionVocabulary` is a `@DefaultBean` — displaceable by any application that wants different English patterns. `SpanishConjunctionVocabulary` is an additive proof-of-concept: "y", "entonces", "y luego", "después de eso", ", y".

One thing Claude caught during review: `Map.copyOf()` throws `NullPointerException` on `get(null)`, which is a contract violation for a method returning `Optional`. If a namespace has no language configured, `null` could propagate to `split()`. A one-line guard fixed it — but it's the kind of bug that hides until a real application sends an edge case through the pipeline.

The `UNICODE_CASE` flag was another review catch. `Pattern.CASE_INSENSITIVE` does ASCII-only folding by default — `después` matches but `DESPUÉS` doesn't. Adding `UNICODE_CASE` costs nothing at runtime and prevents a subtle bug when someone adds a language with non-ASCII conjunctions. Which, given the whole point of this work, is the expected case.

The decomposition pipeline now has a clean extensibility story for its mechanical tier. Add a class, declare a language, list the patterns. The LLM tier already handles everything — the syntactic tier just catches the obvious cases cheaply before the LLM gets involved.
