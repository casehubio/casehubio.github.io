---
layout: post
title: "Three Events, Two Design Choices"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, trust, capability, attestation]
---

# Three Events, Two Design Choices

TrustProjection's metadata handler knew about ATTEST and VOUCH. The D2 spec defines three more event types: CAPABILITY_CHALLENGE, CAPABILITY_PROOF, and ATTEST_CHALLENGE. Wiring them up was straightforward. The interesting part was two weight decisions.

![Metadata event types in TrustProjection](images/2026-12-31-mdp09-capability-event-flow.svg)

**CAPABILITY_PROOF seeds both general and per-capability competence.** Proving you can do code review is evidence of competence twice over — you've demonstrated a specific skill, and you've demonstrated competence in general. The per-capability score gets +1.0 (direct evidence), the general COMPETENCE dimension gets +0.5 (indirect evidence). `DidTrustRecord.forCapability()` already existed for exactly this — a Beta reputation per named capability, separate from the four trust dimensions.

**ATTEST_CHALLENGE partially counters an attestation, it doesn't erase it.** An attestation applies ±0.5 to the target's competence. A challenge against that attestation applies −0.25 — half weight. The reasoning: an attestation is first-hand evidence from someone who observed the work. A challenge is second-hand — disputing someone else's assessment. The original attester still saw what they saw; the challenger may or may not have better information. Half weight reflects that asymmetry.

The asymmetry creates something worth noting: ATTEST_CHALLENGE also reduces per-capability competence, but ATTEST itself doesn't set it. So challenging a code-review attestation can push the target's code-review capability score below 0.5 even though the original attestation never touched it. This is intentional — a challenge is evidence in its own right, not just a negation of the original.

**CAPABILITY_CHALLENGE is a no-op in the projection.** The challenge itself is a protocol message, not evidence of anything. It doesn't change trust any more than asking someone a question changes your opinion of them. The response — CAPABILITY_PROOF — is where trust moves. Protocol enforcement (requiring a challenge before accepting a proof) belongs in the dispatch layer, not in the projection that folds events into state.
