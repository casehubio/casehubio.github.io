---
layout: post
title: "Wiring the Decomposition Pipeline"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, nlp, decomposition, implementation]
series: issue-1140-compositional-utterance
---

# Wiring the Decomposition Pipeline

Continuing from the [design entry](2026-12-14-mdp01-decomposing-multi-intent-utterances.md) — the design is done, the SPI types are on main. This entry covers what happened when we wired the full pipeline: the decorator, the LLM decomposer, the evaluator, and the cross-namespace merge.

## The Decorator Cascade

The `DecomposingIntentNormaliser` sits as a CDI decorator at `APPLICATION + 200`, inside the existing auto-promoter at `APPLICATION + 100`. The cascade follows the same pattern as the broader normaliser pipeline: try the cheap thing first, fall back to the expensive thing.

The delegate gets the full utterance first. If it matches a single intent — `Resolved` or `Ambiguous` — the decorator returns immediately. No decomposition attempted. This is the fast path, and it handles the vast majority of inputs.

When the delegate fails, the syntactic splitter tries to find conjunction boundaries. If it produces clauses and every clause resolves independently against the delegate, the split is accepted. The strict validation here is deliberate — if "turn on lights and lock the door" splits into two clauses but "lock the door" doesn't match any registered intent, the entire syntactic split is rejected. No partial matches at the syntactic tier. The assumption is that if the mechanical splitter can't produce a clean decomposition, its boundary detection is probably wrong.

The LLM decomposer fires only when the syntactic splitter either can't find a split or can't validate one. It understands verb elision and clause reconstruction — turning "set the living room to 22 and the bedroom to 18" into two self-contained utterances. The result is `@RequestScoped` cached per input text, so the same decomposition stays consistent across namespace iterations within a single request.

## Cross-Namespace: The Two-Pass Algorithm

The interesting implementation challenge was cross-namespace resolution. A user says "turn on the lights and play music" — lights resolve in the `home` namespace, music in `entertainment`. No single namespace sees both intents.

The evaluator now works in two passes:

![Two-pass cross-namespace resolution](images/2026-12-14-cross-namespace-merging.svg)

Pass 1 iterates namespaces looking for single-intent matches (the common case). If nothing matches but a `Composed` result appears, it's saved. Pass 2 takes that first `Composed` and walks its unresolved clauses, re-resolving each one across all namespaces. When "play music" fails to resolve in `home` but succeeds in `entertainment`, the clause is replaced with the successful resolution.

The merged `Composed` — with clause resolutions potentially spanning multiple namespaces — goes through `evaluateComposed`, which applies per-clause band escalation. Each clause's namespace determines its tool mapping and calibration context independently.

## The Sealed Hierarchy Tax

Adding `ComposedExecute` to the sealed `ReflexDecision` interface was a one-line type definition and a half-hour of downstream fixes. The Java compiler refuses to compile any switch expression that doesn't handle the new permit — `ReflexAgentProvider`, `ReflexAgentSession`, `ReflexChatModel` all needed updates. For a pre-release platform, this is exactly right. Every consumer that makes a decision based on resolution type was forced to decide what `ComposedExecute` means in its context.

For now, all three delegate to the LLM — composed utterances need the model's reasoning to orchestrate execution. But the type system recorded that decision explicitly rather than letting it happen by default.

## Closing the Learning Loop

The last piece connects decomposition to the existing variation learning infrastructure. When `AutoPromotingIntentNormaliser` sees a `Composed` result where every clause is `Resolved` and within the auto-execute confidence band, it confirms each clause individually through `IntentFeedback.confirmComposed`. Each confirmed clause text gets registered as a variation for its matched intent.

`TemplateBackedIntentFeedback` overrides `confirmComposed` to also report the composition to the `IntentSessionReporter` — which feeds the composition graph. Over time, frequently co-occurring intent pairs become candidates for compound intent promotion (a future phase).

The learning loop means the LLM decomposer gradually works itself out of a job. Each new decomposition it handles correctly produces variations that the mechanical matcher will catch next time. The syntactic splitter handles the clean conjunctions; variations handle the reconstructed clauses. The LLM's role narrows to genuinely novel phrasings.
