---
layout: post
title: "Four States of Not Knowing"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-resolution, spi-design, epistemic-logic, sealed-types, platform-api]
series: issue-1015-nl-compositional-layer
---

# Four States of Not Knowing

The IntentNormaliser design spec has been sitting in `docs/specs/` since the last session — six decisions, four types, a dependency chain from #1074 through #1079. Today we landed the first issue: the SPI types in `platform-api`.

Four types. No dependencies. Straightforward implementation from an approved spec. But the type design is the interesting part — specifically `IntentResolution`, the sealed hierarchy that every caller pattern-matches against.

## The Epistemic Problem

When text arrives and needs to be resolved to an intent, there are three things the system might know: it matched something, it matched nothing, or the text is outside the system's domain entirely. That maps to known/unknown/unknowable in epistemic logic. Three values, three permits, done.

Except there's a fourth case that shows up in practice: the system matched *multiple* intents and can't determine which one the user meant. "Transfer 500" in a banking namespace could be a fund transfer or a balance transfer. The system knows — it found both candidates. It just can't decide between them.

![IntentResolution hierarchy](images/intent-resolution-hierarchy.svg)

Logically, this collapses into Known. The system resolved the input. But at every call site, treating Ambiguous the same as Resolved forces a nested size check inside the match arm — "is this a single result or multiple?" That's the kind of conditional that leaks through an entire codebase. A separate permit eliminates it.

```java
return switch (resolution) {
    case Resolved r   -> execute(r.intent(), r.confidence());
    case Ambiguous a  -> presentCandidates(a.candidates());
    case Unresolved u -> escalateToNextTier(u.originalText());
    case OutOfScope o -> respondConversationally(o.originalText());
};
```

Each arm is a distinct caller action. No nesting, no instanceof chains, no "if candidates.size() > 1" buried inside the Resolved handler. The sealed interface means a missing case is a compile error — adding a fifth resolution state in the future breaks every consumer at compile time, not at runtime.

## Why Ambiguous Carries Resolved Instances

`Ambiguous` holds a `List<Resolved>`, not a `List<AtomicIntent>`. Each candidate carries its own confidence score and extracted fields. The disambiguation UI can show "transfer-funds (87% confidence, amount=500)" alongside "balance-transfer (82% confidence, amount=500)" — the caller has everything it needs to present a meaningful choice without a second resolution pass.

The constraint: at least two candidates. An Ambiguous with one candidate is just a Resolved with extra indirection. The compact constructor enforces this.

## What This Opens Up

The four types are the foundation for #1075 (`TemplateBackedIntentNormaliser`), which wraps `AdaptiveTemplateRegistry`'s three-tier cascade and translates generic match results into intent semantics. The registry stays a generic text-matching engine. IntentNormaliser adds the domain layer: what a match *means*, how confident the system is, and — in Phase 2 — how confirmed matches feed back into the mechanical tier through `VariationCorpus`.

The interesting question is whether the boundary between "unresolved" and "out of scope" is learnable. Right now it's a property of the match result — `Unmatched` with a reason becomes OutOfScope. But a text that's "unresolved" today might be "out of scope" once the system has seen enough negative examples. That's a Phase 2 calibration problem, not a Phase 1 type problem. The types are ready for it.
