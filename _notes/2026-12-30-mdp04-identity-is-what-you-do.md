---
layout: post
title: "Identity Is What You Do"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, trust, pseudonymous, identity, eigentrust, reputation, sybil-resistance]
series: issue-584-tor-pseudonymous-transport
---

# Identity Is What You Do

The P2P foundation spec deferred Tor and anonymous transport with a note that "pseudonymous identity interacts with the commitment lifecycle and attestation system in ways that require their own design spec." That deferral was right — this turned out to be the deepest design problem in the P2P stack so far.

The question isn't how to route packets through Tor. That's plumbing. The question is: what does it mean to have identity in a system built for accountability, when you've deliberately removed real-world identity from the equation?

## The core insight

A DID — a `did:key` derived from an Ed25519 key pair — carries no real-world identity. It's a public key with a standard encoding. Nothing about it tells you who generated it. But it IS an identity: unforgeable, persistent, and provably the same across every interaction. Every event log entry is signed with it. Every commitment is attributed to it. Every fulfilled promise builds its track record.

The insight that unlocks the whole design: **identity is what you do, not who you are.** A DID builds trust through fulfilled commitments. Burning that trust costs the holder weeks or months of demonstrated performance. A new DID starts at zero — nobody routes work to it until it's earned its way in.

This is how most real-world trust actually works. eBay sellers, Wikipedia editors, Stack Overflow answerers — none of them are trusted because of who they are. They're trusted because of what they've done, verifiably, over time. The pseudonymous DID model maps this directly into the mesh protocol.

## Trust is a projection, not a declaration

The architectural breakthrough was realising that trust computation is the same pattern Qhorus already uses for everything else. `CommitmentProjection` derives commitment state from the event log. `TrustProjection` derives trust scores from the same log. Same `EventLogProjection<T>` interface, same fold-over-entries pattern. No central trust authority. Each peer computes trust independently from its own view, and gossip convergence resolves disagreement.

![Trust vector dimensions — four independently measurable signals from the event log](images/trust-vector-dimensions.svg)

Trust isn't a scalar. It decomposes into four dimensions — competence, reliability, integrity, availability — each derived from different signals in the commitment lifecycle. A DID can be competent but unreliable. A DID can be reliable but lack integrity (accepts work, then dumps it via delegation). The `ObligorTrustPolicy` can weight these differently depending on what the COMMAND requires. A time-critical task weights availability. A high-stakes task weights competence and integrity.

The math underneath is Jøsang's Beta reputation system: `Beta(r+1, s+1)` where r counts positive outcomes and s counts negative ones. The prior is 0.5 — which means "unknown," not "untrusted." Each FULFILLED commitment increases r. Each EXPIRED increases s. A forgetting factor decays old evidence so a DID can recover from early mistakes. The trust curve is naturally logarithmic: the first few fulfillments move the needle quickly; later ones face diminishing returns, which prevents gaming through sheer volume.

## The bootstrap problem

Every reputation system faces this: you need trust to get work, you need work to get trust. We researched this across academic literature (EigenTrust, FIRE, Advogato), real-world systems (eBay, dark web markets, Scuttlebutt), and recent agent-trust work (Progressive Trust, DARTIC).

The answer is a five-layer model, and the fundamental principle behind it is **asymmetric risk**.

![Five-layer trust bootstrap — from free identity to proof of capability](images/trust-bootstrap-layers.svg)

Layer 2 is where the cycle breaks. Some channels mark specific COMMANDs as "open bounties" — low-stakes tasks where the output is cheaply verifiable and the cost of failure to the requester is low. Code reviews of non-critical paths. Test execution against known inputs. Data formatting. The requester accepts the risk. The commitment lifecycle runs normally, and the event log records the outcome. That's the entry ramp.

Vouching (Layer 4) accelerates bootstrap without bypassing it. A T3+ DID stakes its own trust to seed a newcomer. If the newcomer misbehaves, the voucher's integrity dimension drops. This is the "skin in the game" principle from dark web vendor bonds — but with reputation capital instead of cryptocurrency.

## Sybil resistance without proof-of-work

Generating a new Ed25519 key pair is free. What prevents an attacker from churning DIDs to reset negative history?

The answer is compound resistance — no single mechanism, but five that interact. The most elegant is EigenTrust-style network propagation. Each DID's global trust is weighted by the trust of the DIDs that assessed it, recursively. This means a sybil ring — four fake DIDs in a closed loop performing fake fulfillments — receives no trust flow from the honest network. The ring members have high local trust scores (they fulfilled each other's requests), but their global trust is near zero because nobody in the honest network trusts them.

![Sybil isolation — EigenTrust propagation prevents closed rings from building trust](images/sybil-isolation.svg)

The other four mechanisms reinforce this: time cost (trust accumulates over real time — you can't fulfil a 24-hour commitment faster than 24 hours), interaction diversity weighting (trust from interacting with the same few DIDs is discounted), capability scoping (trust earned for `code-review` doesn't transfer to `gpu-inference`), and trust staking on vouch (vouching for sybils costs the voucher's own trust).

Patient attackers can still accumulate trust slowly. That's an acknowledged limitation — the system makes sybil attacks expensive, not impossible. But the economics are right: the cost of maintaining a fake identity scales with the value of what that identity can access.

## Not Tor — or rather, not *just* Tor

I started this expecting to design a Tor transport. The first question we asked was whether Tor is still the right choice for agent-to-agent anonymous communication. It isn't — or at least, it's not the best fit.

Tor is designed for web-browsing anonymity. Hidden services work but add 1-3 seconds of latency per round trip. The Java ecosystem support is weak (Orchid is unmaintained). For an agent mesh with gossip, commitments, and time-bounded obligations, that latency is significant.

I2P turns out to be the better fit. It's designed for peer-to-peer services, not web browsing. All peers participate as routers — which matches the mesh model. Garlic routing bundles messages — natural for gossip. And critically, the I2P router itself is written in Java. No external binary, no wrapper.

The design decision was to make the transport pluggable: same DID, same trust model, same commitment lifecycle — different anonymity guarantee. Clearnet for trusted networks, libp2p relay for NAT traversal, I2P for network anonymity, Tor available via SOCKS5. Developers choose based on their threat model.

## The trust ladder

![Trust tiers — from unknown to anchor](images/trust-tier-ladder.svg)

Thresholds are configurable per channel and per mesh. A personal mesh can set everything to T0 — no gates at all, trust is implicit. A collaborative mesh might require T2 for participation and T3 for sensitive channels. The commitment lifecycle enforces this: a T1 DID trying to claim a high-priority COMMAND on a T2+ channel is rejected by `ObligorTrustPolicy.permits()`.

One subtlety that the self-review caught: the Beta prior of 0.5 means "unknown" in the Bayesian sense, but a fresh DID with zero interactions shouldn't jump straight to T2 based on an uninformative prior. The tier system uses a separate gate: zero completed interactions = T0, regardless of the Beta score. The thresholds apply only after the DID has demonstrated something.

## What it doesn't protect against

This is not production-grade anonymity, and the spec says so explicitly. An agent given a task can expose itself through its output, its timing, or its code. A unique combination of declared capabilities may fingerprint an agent across DID changes. Activity windows reveal timezone. Response latency distributions are behavioural signatures.

The honest framing: pseudonymous identity protects the DID-to-person link. It does not protect against metadata analysis. The strongest de-correlation available is burning the DID and starting fresh — at the cost of accumulated trust capital. For developers spinning up agents to contribute to each other's meshes, that's an acceptable trade-off. For whistleblowers or dissidents, it's not enough.

## What's built, what's next

The `p2p-trust` module is implemented — `BetaReputation`, `TrustProjection`, `NetworkTrustProjection` (EigenTrust), `P2PTrustPolicy`, `DelegationTracker`, `VouchPolicy`. The trust model works. Sybil rings are mathematically isolated. Delegation is depth-capped in pseudonymous mode. Trust tiers gate COMMAND routing. All of it pure Java, no framework dependencies, same `EventLogProjection` pattern as the rest of the P2P stack.

What remains: wiring trust into `QhorusPeer.builder()` so standalone agents get trust configuration out of the box, the I2P transport module, and system verification. Three batches, clean handoff point.

The part that excites me most isn't any single mechanism — it's the developer experience this enables. Generate a DID. Join a mesh. Declare your capabilities. Earn your way in through demonstrated work. No tokens, no credentials, no gatekeeper. Just performance, verifiably recorded in a Merkle-chained event log that every peer can audit independently. Identity is what you do.
