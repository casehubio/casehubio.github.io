---
layout: post
title: "Don't Ask the LLM When Trust Math Already Knows"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [routing, cascade, composition, performance, signal-providers]
---

# Don't Ask the LLM When Trust Math Already Knows

Every routing decision in the engine was paying for an embedding service call. Every one — even when the trust score was 0.95 and the workload differential was three-to-one. The `ComposableAgentRoutingStrategy` blended all signal providers in parallel, every time, regardless of how obvious the answer already was.

The cost wasn't hypothetical. `SemanticSignalProvider` calls an embedding service: 100-500ms per routing decision. The five mechanical providers — workload, trust, experience, goal, personality — collectively finish in under 5ms. For the majority of routing decisions where the mechanical signals produce a clear winner, those milliseconds are waste.

## The cascade idea

Cascade composition mode tries cheap strategies first. If the best candidate's blended score from the mechanical tier exceeds a confidence threshold, return that result. Only invoke the LLM tier when the mechanical signals don't produce a confident answer.

![Blend vs cascade comparison](images/cascade-blend-comparison.svg)

The concept is straightforward — langchain4j's `ConfidenceCascade` does the same thing across model tiers (cheap LLM → expensive LLM). Here the cascade is across strategy *types*: mechanical math → LLM embeddings.

## Where does the cascade decision belong?

I initially placed the cascade logic in the `RoutingSignalAssembler` — it already iterates providers, so grouping by tier felt natural. Claude's design review caught the flaw: the assembler would need to duplicate the full scoring logic (weighted averages with Exclude/Escalate short-circuit and per-candidate weight normalisation) just to check whether the mechanical tier was confident enough.

The assembler's contract is "invoke providers, return signals." The cascade threshold check is a *decision* — "is this tier's best score good enough?" — and decisions belong in the strategy. The fix was clean: the assembler gained an `assembleTier()` method that filters providers by tier and returns their signals. The strategy drives the cascade loop, calling `assembleTier()` per tier and applying its own existing scoring logic after each one.

![Strategy cascade flow](images/cascade-type-hierarchy.svg)

## Providers declare their own cost tier

Each `RoutingSignalProvider` declares its tier via a default method:

```java
default RoutingTier tier() {
    return RoutingTier.MECHANICAL;
}
```

All five existing providers inherit the default. `SemanticSignalProvider` overrides to `RoutingTier.LLM`. The tier represents the *kind* of work — in-memory arithmetic vs external service call — not deployment-specific latency.

![Provider tier grouping](images/cascade-tier-providers.svg)

## Auto-detection as default

CASCADE activates automatically when the assembler discovers providers across multiple tiers. If every provider is MECHANICAL (no semantic module on the classpath), there's nothing to cascade — it falls back to BLEND with zero overhead. Explicit YAML configuration overrides in either direction:

```yaml
compositionMode: blend        # force all providers to run always
cascadeThreshold: 0.85        # higher confidence required to skip LLM
```

The default cascade threshold is 0.8 — deliberately distinct from the escalation threshold (0.7) to prevent operators from assuming they're coupled. "Confident enough to skip the LLM tier" and "confident enough to avoid human escalation" are independent decisions that should move independently.

## The audit trail

When cascade short-circuits, `RoutingSelection` captures which tier resolved the selection and which tiers were skipped. The `Candidate.phase` field — previously always `"blended"` — now carries the resolving tier name, and a `skippedTiers` list makes the short-circuit visible in the ledger.

An operator looking at a routing audit can see: this decision was made by the mechanical tier at score 0.92, the LLM tier was not invoked. When the cascade falls through all tiers without meeting the threshold, the result looks identical to BLEND — a known limitation, not a bug. If distinguishing fallthrough from explicit BLEND becomes important, a future `"cascade-fallthrough"` phase value is an easy addition.

## What this opens up

The cascade pattern extends naturally. A `MEDIUM` tier between MECHANICAL and LLM could accommodate providers that do local model inference (ONNX, small classifiers) — more expensive than arithmetic, cheaper than a remote embedding call. The `RoutingTier` enum and `assembleTier()` method handle N tiers with no code changes to the strategy. The only requirement is that `RoutingTier` ordinal order reflects cost ordering, which the enum definition guarantees.

The more immediate win is operational: deployments with the semantic routing module get automatic cost savings on every routing decision where mechanical confidence is sufficient. No configuration required.
