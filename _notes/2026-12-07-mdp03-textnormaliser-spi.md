---
layout: post
title: "One Interface for Five Normalisers"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, spi, normalisation, platform-api]
---

# One Interface for Five Normalisers

The cross-repo audit for the self-improving NLP engine (#1052) turned up something I expected but hadn't quantified: five independent text normalisation stacks across platform. template-registry has its own tokeniser. nlp-svo has its own lemmatiser. rule-language has PreTokeniser and WordClasses. neocortex has its own normaliser. The connectors have ad-hoc string munging scattered across half a dozen classes.

Each one does roughly the same thing — take a string, produce a canonical form for matching — and each one does it differently, with different assumptions about what "canonical" means. template-registry cares about exact token match. rule-language cares about case folding and word-class equivalences. nlp-svo cares about morphological reduction. All valid strategies, but there's no shared contract between them.

![TextNormaliser SPI convergence](images/textnormaliser-spi-convergence.svg)

The fix is a shared SPI in platform-api — the zero-dependency module that every other module already depends on. `TextNormaliser` is a `@FunctionalInterface` with a single method: give it a string, get back a `NormalisedText` with a canonical form and a set of variants. The variants matter because normalisation isn't always a function that maps to exactly one output — a lemmatiser might consider "running" and "ran" as equivalent forms alongside "run", and a consumer searching for matches needs all of them.

```java
@FunctionalInterface
public interface TextNormaliser {
    NormalisedText normalise(String text);
}

public record NormalisedText(String canonical, Set<String> variants) {
    public NormalisedText {
        Objects.requireNonNull(canonical);
        variants = Set.copyOf(variants);
    }
}
```

The interface contract says implementations must be stateless and thread-safe. The record does defensive copying on the variants set. That's the entire surface area — two types, no dependencies, no framework coupling.

What I like about this shape is that it doesn't try to unify the normalisation strategies themselves. template-registry's exact-match tokeniser and rule-language's word-class equivalence system solve genuinely different problems. Forcing them through the same algorithm would be wrong. But giving them the same return type means consumers can compose normalisers, chain them, or swap strategies without touching their own code. A similarity function that works with `NormalisedText` works with any normaliser — and that's exactly what #1059 (SimilarityFunction SPI) will build on.

The implementations come in later issues from the Phase 0 audit. This is just the contract — the seam where the five stacks can converge without being forced into a single approach.
