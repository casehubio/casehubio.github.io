---
title: Wiring the SPI consumers
date: 2026-12-07
entry_type: note
subtype: diary
tags: [nlp, spi, migration, qhorus, mvel, expression-engine]
series: nl-compositional-layer
---

The NLP SPIs are defined. Now the question is: who actually uses them?

## The qhorus audit

The Phase 0 audit had noted qhorus governance pattern matching was "not yet audited in detail." I wanted to know exactly what NLP-adjacent patterns lived there before moving on to the migration work.

Three areas turned up real consumers. The first is a direct duplication: qhorus has its own `JaccardSimilarity` class in the watchdog subsystem — word-level tokenization, punctuation stripping, Jaccard coefficient — functionally identical to the `JaccardSimilarityFunction` we just built in platform-api. The watchdog uses it for loop detection (is an agent repeating itself?) and echo chamber detection (are agents echoing each other?). That's a clean swap.

The second is governance corpus matching. `GovernanceActMatchingService` passes raw message content to platform's `InMemoryTemplateRegistry` for regex matching against 5 corpus YAML files. No normalisation, hardcoded 1.0 confidence, hand-authored variations only. Case mismatch between "Assigning" and "assigning" is a match failure. The normalisation chain, confidence scoring, and variation corpus SPIs all have natural landing spots here.

The third is a one-liner: `CorpusExpansionService.normalise()` does `content.toLowerCase().replaceAll("\\s+", " ").trim()` for deduplication. That's what `CaseFoldingTextNormaliser` does, except through the SPI.

Everything else — the four built-in channel protocols, the routing bridge, the notification bridge, the inbound normaliser — operates on message types, sender IDs, and commitment states. No text content inspection at all. The protocol evaluation pipeline is pure structural governance enforcement.

Four issues filed on qhorus: #560 through #563.

## Migrating LemmatisedKeywordFilter

The first real migration target was closer to home. `LemmatisedKeywordFilter` in `template-registry-nlp-svo` calls `NlpTokenizer.tokenize()` to get lemmas for keyword extraction and affinity scoring. The structural matcher also uses `NlpTokenizer`, but for a different purpose — per-token surface/lemma/POS annotations for element-by-element alignment. The issue was decoupling the keyword filter from the tokenizer while leaving the structural matcher alone.

The migration replaces two entry points. `extract()` now takes a `TextNormaliser` instead of `NlpTokenizer` — it normalises the pattern text, splits the canonical form into words, and filters stop words. `affinity()` now takes `NormalisedText` instead of `List<AnnotatedToken>` — it compares keyword sets from canonical forms directly.

`SvoMatchingStrategy` picks up a `TextNormaliser` through CDI injection and stores it in the `SvoIndex`. At match time, `selectCandidates()` joins token surfaces, normalises via the SPI, and passes the result to the keyword filter. The structural matcher still gets the same `List<AnnotatedToken>` it always did.

The ripple was wider than expected. `AdaptiveTemplateRegistry` in `template-registry-llm` calls both `LemmatisedKeywordFilter.affinity()` and `NlpTemplateCompiler.compile()` — both signatures changed. Each namespace now stores a `TextNormaliser` alongside its tokenizer, and the affinity calls normalise the input text before comparison.

617 tests across four modules, zero failures.

## The MVEL variable-typing fix

The last item was different territory — a deferred bug from the expression probe during #1020. `MvelExpressionEngine` lazy-compiles MVEL expressions on first eval, using `MVEL.getTypeMap(evalContext)` to infer variable types from whatever values happen to be in the first context. If a variable is null on the first call, MVEL sees `Object` and can't resolve property access on subsequent calls even when the value is present.

The fix adds a typed compile overload: `compile(expression, contextType, resultType, variables, variableTypes)`. The declared types are merged into MVEL's `Declaration.from()` via `Type.type()`, so the compiler knows each variable's type regardless of runtime values. The `ExpressionEngine` SPI gains a default method that delegates to the existing 4-arg compile, so all existing consumers are unaffected.

Both `LazyMapMvelExpression` and `PojoAdapterMvelExpression` store the declared types and use the new `compileMapEvaluator` overload when types are present. The rule-language filter compiler in #1021 can now pass its known variable types through, and MVEL will resolve property access correctly from the start.

## What this opens up

The SPI consumer pattern is now proven in both directions: template-registry-nlp-svo consumes `TextNormaliser` for keyword normalisation, and qhorus has four filed issues to consume `SimilarityFunction`, `NormalisationChain`, `ConfidenceScore`, and `TextNormaliser` for governance matching. The MVEL fix unblocks typed filter evaluation for the rule language's forward-rule compiler.

The deferred item — migrating template-registry-llm to neocortex's `DenseEmbedder` SPI — is waiting on the neocortex dependency being available in the slot. The SPIs from #1058–#1067 need to land on main first, which happens when this branch closes.
