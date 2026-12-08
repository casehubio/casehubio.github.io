---
layout: post
title: "The Match That Forgot Its Case"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, normalisation, nlp, corpus-matching]
---

# The Match That Forgot Its Case

Governance corpus matching had a blind spot. "Assigning bug-123 to Alice" and "assigning bug-123 to alice" are the same intent, the same speech act, the same governance obligation — but only the second one matched. The corpus patterns were lowercase; the input was whatever the agent sent. Case mismatch meant missed governance acts, which meant missing ledger annotations, which meant gaps in the compliance trail.

The same problem existed for whitespace. Double spaces, leading whitespace, trailing whitespace — all invisible to a human reader, all fatal to a regex match.

## Two normalisation points, one chain

The fix is straightforward once you see it has to happen in two places.

![Before/after normalisation flow](images/normalisation-before-after.svg)

**Input normalisation** happens in `GovernanceActMatchingService.match()`. Before the content reaches `registry.match()`, the `NormalisationChain` strips and collapses whitespace, then case-folds to locale-root lowercase. The original content is untouched — only the matching path sees the normalised form.

**Pattern normalisation** happens at bootstrap. `GovernanceCorpusBootstrap` runs the same chain over every pattern when loading the YAML corpus files. This matters because some patterns have uppercase literals — `"I'm assigning ${task} to ${assignee}"` has a capital I. Without normalising the patterns too, the lowercased input `"i'm assigning..."` would never match.

The key insight: `${variable}` markers survive normalisation unchanged. `${task}` lowercased is still `${task}`. So the whole pattern string can pass through the normaliser without special variable-escaping logic.

## What the chain does

The `NormalisationChain` composes two platform SPIs:

1. **`WhitespaceTextNormaliser`** — strips leading/trailing whitespace, collapses runs of whitespace to single spaces
2. **`CaseFoldingTextNormaliser`** — `Locale.ROOT` lowercase, consistent cross-locale

The chain is the same instance at both normalisation points. CDI wires it in `CdiGovernanceActMatchingService`; the bootstrap uses a static constant. If a third normaliser is added later — lemmatisation, diacritics stripping — it slots into the chain without touching the matching or bootstrap code.

The `GovernanceActMatchingService` accepts the normaliser as an optional constructor parameter. The backward-compatible two-arg constructor passes `null`, and `match()` skips normalisation when no normaliser is present. Existing code that constructs the service directly — the CDI-free tests in `runtime-core` — can choose whether to normalise.

## What this opens up

Governance act detection now works regardless of how agents format their messages. An agent that capitalises sentence-initial words, one that SHOUTS, and one that whispers in lowercase all produce the same governance annotations in the ledger. The compliance trail is no longer fragile to surface-form variation.

The normalisation chain is also the insertion point for deeper NLP if the corpus ever needs it. Lemmatisation would let "assigned" match patterns written as "assigning" — but that's a decision for another day, and one that needs measurement before commitment.
