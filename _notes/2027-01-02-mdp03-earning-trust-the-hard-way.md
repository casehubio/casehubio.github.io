---
layout: post
title: "Earning Trust the Hard Way"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, trust, sybil-resistance, pseudonymous, beta-reputation]
---

# Earning Trust the Hard Way

The pseudonymous trust model had a gap you could drive a sybil army through. Every fulfilled commitment earned the same trust weight, regardless of who requested the work. A DID could farm trust by fulfilling a hundred trivial commitments for a single cooperative counterparty, and the trust scores would be indistinguishable from a peer that had worked with a hundred different requesters.

Three problems, one session.

## Dead Code and Invisible Ceilings

The AVAILABILITY trust dimension existed as an enum constant. Four dimensions in `TrustDimension` — COMPETENCE, RELIABILITY, INTEGRITY, AVAILABILITY — but only three were ever written to. AVAILABILITY was decoration. No event in the entire projection pipeline touched it.

The consequence was worse than it looked. Trust tier is determined by the *minimum* dimension. AVAILABILITY started at 0.5 (the Beta prior for "unknown") and could never move. That capped every peer at T2 forever — T3 (0.8) was mathematically unreachable. Which also meant vouching was broken, because `VouchPolicy` requires T3+ to vouch.

![Trust dimensions before and after](images/availability-dimension.svg)

The fix has two parts. FULFILLED events now record a positive signal on AVAILABILITY — a completed commitment proves the peer was reachable and responsive. Two new METADATA event types handle the negative side: `PEER_TIMEOUT` fires when a peer fails to respond to a COMMAND within the expected window, `PEER_DEPARTURE` when a peer leaves the mesh with open commitments, penalising proportionally to how many commitments were abandoned.

## The Diversity Problem

`TrustProjection` was blind to counterparty identity. The payload format was `commitmentId|outcome` — just the commitment reference and what happened to it. Who *requested* the work wasn't in the event. Without that, the projection couldn't distinguish diverse interactions from a closed loop between two colluding DIDs.

I extended the payload to `commitmentId|outcome|counterpartyDid`. Backward compatible — events with two fields still parse and apply at full weight, so replaying historical logs works unchanged.

With the counterparty visible, `DidTrustRecord` now tracks a set of unique counterparties alongside the total interaction count. The diversity factor scales the trust weight:

```
diversityFactor = min(1.0, uniqueCounterparties / (totalInteractions × threshold))
```

A DID interacting with 10 different counterparties keeps full weight. A DID that farms all its trust from one counterparty converges toward zero. The threshold (default 0.3) controls how quickly the discount bites — at 30% unique-to-total ratio, you're at full weight; below that, the discount is proportional.

![Trust weight composition](images/trust-weight-composition.svg)

## Rate Limiting — Time Has a Cost

Diversity alone doesn't prevent rapid trust accumulation. A sybil operator with 50 DIDs could rotate counterparties and earn legitimate diversity scores. The time cost mechanism caps trust-earning events at three per day. Event four and beyond still record as interactions in the Beta distribution — they count toward your interaction history — but contribute zero trust weight. The score doesn't move.

The two factors compose multiplicatively: `effectiveWeight = baseWeight × diversityFactor × rateFactor`. Both throttles active simultaneously means near-zero effective weight. Either one alone is sufficient to slow gaming.

This interacts with the inactivity decay we wired earlier in the session. Decay (λ=0.95 per day) reduces old evidence over time; rate limiting prevents new evidence from accumulating too fast. Together they establish a sustainable trust velocity — you can't earn faster than the cap, and what you've earned decays when you go quiet. The ceiling is lower than uncapped earning with no decay, which is the point.

## Five Layers Deep

![Sybil resistance layers](images/sybil-resistance-layers.svg)

The design spec outlined five compound sybil resistance mechanisms. Three were already working: EigenTrust topology isolation, vouch staking, and capability scoping. This session completed the remaining two: requester diversity weighting and time cost via diminishing returns.

They layer. A sybil ring where four DIDs fulfil commitments for each other in a closed loop hits all five walls: each pair has only one unique counterparty (diversity catches it), the closed subgraph receives no trust flow from honest peers (EigenTrust catches it), trust earned in one capability doesn't transfer to another (scoping blocks lateral movement), the rate cap prevents rapid accumulation even with rotating partners, and any vouching attempt costs the voucher's own hard-earned reputation.

None of these walls is individually impenetrable. A patient attacker with enough real DIDs and enough time can work around any single mechanism. The compound cost is the defence — breaking all five simultaneously requires more investment than the trust capital you'd gain.

## The Review Found Two More

We ran a review pass before closing. It caught two things.

First, the AVAILABILITY ceiling — the finding I described above. FULFILLED events never boosted AVAILABILITY, making T3+ unreachable. That was a fix-now item.

Second, `AbandonmentPolicy.selectDelegate()` was calling `forCapability()` on every `DidTrustRecord` during its stream filter. `forCapability()` uses `computeIfAbsent` — so querying whether a peer *has* a capability was silently *creating* an empty capability entry for every peer that didn't. We added a `hasCapability()` non-creating check.

A third finding — rate limiting zeroing negative events as well as positive ones — is filed as a follow-up. An attacker could front-load three positive events in a window and then fail freely for the rest of the day. The voucher penalty still fires, but direct dimension damage is suppressed. The fix is to exempt FAILED and EXPIRED from rate limiting.

`SybilConfig` makes all of this tuneable per mesh. `SybilConfig.defaults()` gives you the full resistance suite. `SybilConfig.disabled()` turns it off — appropriate for personal meshes where all DIDs belong to the same operator and sybil resistance is just friction.
