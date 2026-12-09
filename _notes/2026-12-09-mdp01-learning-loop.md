---
layout: post
title: "Teaching the IntentNormaliser to Learn"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, intent-normaliser, learning-loop, variation-corpus]
---

# Teaching the IntentNormaliser to Learn

The IntentNormaliser resolves raw text into intents through a three-tier cascade: regex, structural NLP, and LLM fallback. The cascade works, but every novel phrasing that reaches the LLM tier stays there permanently. The cost curve is flat — no matter how many times someone says "show me my balance," if the mechanical tier doesn't have that exact phrasing, the LLM handles it every time.

The learning loop changes this. When a resolution is confirmed as correct — either by a caller accepting it or by the system's own confidence — the original text is registered as a variation in the VariationCorpus. Next time the same phrasing arrives, the mechanical tier matches it directly. The LLM never sees it again.

## The Feedback SPI

The first decision was where `confirm()` belongs. IntentNormaliser is `@FunctionalInterface` with a single `resolve()` method — adding confirmation there would break the contract and mix two concerns. Resolution is stateless and synchronous. Learning mutates the corpus.

I went with a separate `IntentFeedback` SPI:

```java
@FunctionalInterface
public interface IntentFeedback {
    void confirm(IntentResolution.Resolved resolved, String originalText);
}
```

The caller provides the original text because `Resolved` carries the intent identity and confidence but not the raw input — that's the caller's context, not the resolution's. The implementation looks up the namespace's corpus via `VariationCorpusRegistry` and calls `register()`. If no corpus exists for the namespace, it logs a warning and skips — the namespace might not have learning enabled yet.

## Auto-Promotion

Explicit confirmation works, but the real value comes from automation. A CDI `@Decorator` on IntentNormaliser intercepts every `resolve()` call and auto-confirms results in the `AUTO_EXECUTE` confidence band:

```java
if (enabled && result instanceof IntentResolution.Resolved resolved
        && resolved.confidence().band().ordinal() <= minBand.ordinal()) {
    feedback.confirm(resolved, text);
}
```

The band comparison uses ordinal ordering — `AUTO_EXECUTE(0)` is the highest confidence, so `ordinal() <= minBand.ordinal()` widens the net as you lower the threshold. Setting `casehub.intent.auto-promote.min-band=CONFIRM` would auto-promote anything the system is reasonably confident about, not just the near-certainties.

The decorator wraps the resolution transparently. Callers don't know auto-promotion is happening — they inject `IntentNormaliser` and get the decorator around the real implementation. The side-effect is guarded with a try-catch so a failure in the feedback path never breaks the resolution flow. Claude caught that one during review — `confirm()` calls `CollisionDetector.detect()` under the hood, and a misconfigured registry shouldn't prevent the caller from getting their resolution back.

## Collision Detection

The safety gate. Before registering any variation, we test it against all intents via `CollisionDetector` from the template registry. If "transfer 500 to savings" matches intent `transfer-funds` but someone is trying to register it under `check-balance`, the registration is rejected and logged.

This lives inside `TemplateBackedIntentFeedback.confirm()`, not as a separate decorator. Collision detection is a safety invariant — it must always run before variation registration. Making it configurable or optional would be a mistake.

![IntentNormaliser Learning Loop](images/2026-12-09-learning-loop.svg)

## The Cost Curve

The three pieces compose into a self-improving loop: resolve → auto-promote → collision-check → register → next resolve matches mechanically. Each successful resolution grows the mechanical tier's coverage. The LLM tier handles fewer and fewer requests as the corpus accumulates confirmed phrasings.

The interesting question for confidence calibration — the next piece — is what happens when the system starts tracking precision per band. If the `AUTO_EXECUTE` band's observed accuracy drops below its implied threshold, the auto-promotion gate tightens automatically. The learning loop becomes self-correcting, not just self-improving.
