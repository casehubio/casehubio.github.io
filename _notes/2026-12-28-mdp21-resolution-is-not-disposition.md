---
layout: post
title: "Resolution Is Not Disposition"
date: 2026-12-28
entry_type: note
subtype: diary
projects: [casehubio/fsitrading]
tags: [interceptor-chain, voice-interaction, composition, single-responsibility, risk-gating]
---

# Resolution Is Not Disposition

The voice interceptor chain had a composition bug hiding in plain sight. `ReflexInterceptor` did two things: it resolved what the user wanted ("halt orders" → `halt-orders` intent), and it decided what to do about it (confidence is 0.98, auto-execute). Those two decisions came out as a single `Execute` result, which terminated the chain.

The problem: `TradingRiskInterceptor`, sitting at a higher priority number, never got to run. The chain was already done. A trader could say "halt orders" with perfect confidence, and it would auto-execute — no risk check, no confirmation prompt, nothing. The risk interceptor existed, was tested, was wired into CDI. It just never fired.

The root cause isn't priority ordering. It's that resolution ("what does the user want?") and disposition ("should we auto-execute?") are different concerns jammed into the same interceptor. The moment `ReflexInterceptor` returned a terminal result for a resolved intent, no downstream interceptor could intervene.

## The Split

We pulled `ReflexInterceptor` apart into two interceptors that communicate through the context metadata map:

| Priority | Interceptor | Does | Returns |
|----------|------------|------|---------|
| 100 | `IntentResolutionInterceptor` | text → intent, enriches metadata | Always PassThrough |
| 200 | `IntentExecutionInterceptor` | reads resolved intent, applies confidence | Execute, Gate, or PassThrough |

![Split interceptor pipeline](images/interceptor-split-pipeline.svg)

The gap between 100 and 200 is the composition point. Any domain interceptor can slot in there, read the resolved intent from metadata, and gate it before execution fires. `TradingRiskInterceptor` at 150 reads `resolvedIntent` from the metadata map, evaluates the risk level, and returns `Gate(CONFIRMATION)` for medium-risk operations or `Gate(DUAL_APPROVAL)` for high-risk ones. If it returns `PassThrough`, `IntentExecutionInterceptor` at 200 applies the confidence-based disposition as before.

The key: `InterceptContext` carries a mutable `HashMap` for metadata. Resolution enriches it (`resolvedIntent`, `resolvedNamespace`, `confidenceBand`, `confidenceScore`). Every subsequent interceptor reads from the same map. No new types, no additional coupling — the metadata map is the communication channel.

## The Confirmation Sub-Turn

A gate needs a follow-up. The trader says "halt orders", the system responds "Medium-risk operation: halt-orders. Confirm to proceed." Now what?

`SpeechSession` stores a `PendingGate` with the original text, the enriched metadata, and a 60-second TTL. On the next user input, it checks for affirmatives ("yes", "confirm", "go ahead"). If it matches, it re-evaluates the entire chain — same original text, same metadata, but with `gateConfirmed: true` added. `TradingRiskInterceptor` sees the flag and returns `PassThrough`. `IntentExecutionInterceptor` fires and produces `Execute`.

The chain is still the authority on what executes. The confirmation doesn't bypass it — it replays through it with one metadata flag changed.

One subtlety caught during testing: after the first gate prompt, `FloorState` marks the turn as unacknowledged. When the confirmation tries to speak ("Executing halt-orders"), the proactive speech path sees `hasUnacknowledgedTurn()` and suppresses it. The fix: `expireUnacknowledged()` before the confirmation speech. The user saying "yes" is an implicit acknowledgement of the prompt — the floor should be clear.

## Backward Compatibility

Apps that don't have a domain risk interceptor get Resolution(100) → Execution(200) with nothing in between. The behavior is identical to the original `ReflexInterceptor` — resolve the intent, apply confidence, return the result. `ReflexInterceptor` itself is retained for apps that want the combined behavior without the split.

The split doesn't change the chain's evaluation semantics. Terminal results still terminate. PassThrough still continues. The only new convention is that Resolution always returns PassThrough and enriches metadata instead.
