---
layout: post
title: "Detection, Not Prevention"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, trust, equivocation, governance, merkle, eigentrust]
---

# Detection, Not Prevention

Blockchain prevents double-spending through global consensus — every node agrees on which transaction is canonical before it becomes final. Qhorus has no global consensus. The event log uses per-agent Merkle chains with gossip replication and causal ordering via vector clocks. So what stops a DID from publishing two contradictory entries at the same chain position to different peers?

Nothing stops it. But the economics make it irrational.

## The insight that makes consensus unnecessary

If a DID publishes two entries with the same `previousHash` — a chain fork — any peer receiving both entries has unforgeable proof: two entries, both validly signed by the same Ed25519 key, at the same chain position, with different content. No vote needed. No arbitration. The math proves who lied.

The punishment is total trust destruction. The DID's integrity dimension drops to effectively zero via `BetaReputation.condemn()`, which sets `s = 1,000,000` — enough negative evidence to overwhelm any amount of accumulated positive history. With default decay (λ=0.95), recovery takes thousands of cycles. For practical purposes, the DID is dead.

This is the same economic argument that makes blockchain work, without the consensus cost. The cost of equivocation (permanent trust death) exceeds any benefit from forking the chain. The incentive structure prevents the attack without preventing the action.

![Equivocation detection flow](images/equivocation-detection-flow.svg)

## The API change that captures the evidence

The old `EventLog.append()` returned void and threw `IllegalArgumentException` for all failures — bad signature, broken chain, tampered content, and equivocation all looked identical. Every gossip ingestion point caught and discarded the exception. Evidence was silently lost.

The new API returns a typed `AppendResult`:

```java
public record AppendResult(Status status, EventLogEntry entry,
                           EquivocationProof equivocationProof) {
    public enum Status { ACCEPTED, REJECTED, EQUIVOCATION_DETECTED }
}
```

![Before and after API comparison](images/append-result-api.svg)

The fork detection logic walks the agent's chain looking for an entry whose hash matches the received entry's `previousHash`. If found and the next entry in the chain has a different hash — that's the fork. The proof record holds both conflicting entries. Any peer can verify it independently: check that both share the same `previousHash`, both have different hashes, and both signatures verify against the equivocating DID's public key.

The detecting peer emits the proof as an `EQUIVOCATION_PROOF` event in its own chain, which propagates via normal gossip. This handles the partition attack — where the equivocating DID deliberately sends entry A to one half of the mesh and entry B to the other, so no single peer sees both through gossip alone.

## Trust-weighted governance

With equivocation detection in place, the trust model becomes a governance mechanism. Three decision types, each with different risk profiles:

| Decision | Default quorum | Vote duration | Risk |
|----------|---------------|---------------|------|
| Channel policy | 50% | 24 hours | Moderate, reversible |
| DID banning | 67% | 72 hours | High, hard to reverse |
| Mesh federation | 75% | 7 days | Structural, permanent |

Each DID's vote is weighted by its EigenTrust-propagated network trust score — not raw vote count. A sybil ring of three DIDs voting together carries almost no weight because EigenTrust gives weakly-connected subgraphs near-zero trust. One honest T3 peer's vote outweighs them all.

![Sybil resistance in governance voting](images/governance-vote-weighting.svg)

`GovernanceProjection` follows the same pattern as `TrustProjection` — it implements `EventLogProjection<GovernanceState>`, processes `GOVERNANCE_PROPOSE` and `GOVERNANCE_VOTE` events from the METADATA domain, and computes outcomes deterministically. Every peer processing the same event log reaches the same conclusion independently. No "who declares quorum?" problem — that would be consensus in disguise.

The outcomes are advisory. `GovernanceState` tells you what the mesh decided; consumers enforce locally. A passed DID_BAN means `P2PTrustPolicy` stops routing work to that DID. A passed CHANNEL_POLICY raises the channel's trust floor. Same pattern as trust scores — computed, not declared.

## The design choice I keep returning to

The vote payload uses JSON while VOUCH, ATTEST, and the other existing METADATA events use pipe-separated strings. I could have kept pipe separation for consistency, but governance payloads are structurally richer — proposal ID, decision type, nested action payload, quorum threshold, expiry timestamp, rationale. Pipe-separated parsing for 7+ fields with nested objects is fragile enough that I'd rather have two conventions than one bad one. The hash computation doesn't care — it hashes payload bytes regardless of format.

The equivocation detection, the governance projection, and the trust penalty form a reinforcing loop. The event log provides tamper-evident records. The trust model scores behaviour from those records. Governance uses trust scores to weight decisions about the mesh itself. And equivocation detection uses the trust model to punish actors who try to corrupt the event log. Each layer strengthens the others. None of them needs an external authority.
