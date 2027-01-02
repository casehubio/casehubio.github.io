---
title: "Trust Across the Boundary"
date: 2027-01-02
author: Mark Proctor
entry_type: note
subtype: diary
projects:
  - casehubio/qhorus
tags: [federation, eigentrust, p2p, trust-model]
---

# Trust Across the Boundary

The pseudonymous trust model works inside a single mesh. A DID earns
trust through fulfilled commitments, EigenTrust propagates it, sybil
resistance gates it. But a mesh is a boundary — trust earned in one
mesh means nothing in another. Federation is the protocol that carries
trust across that boundary.

The core question isn't whether to federate. The governance vote already
decides that (#599 gave us trust-weighted voting with T4-proposer gates
and 75% quorum for federation decisions). The question is *how* — what
crosses the boundary, in what form, and under what constraints.

## The Synthetic Anchor

I wanted a clean trust boundary. When mesh A federates with mesh B,
mesh B should appear as a single entity in mesh A's trust computation —
not as a swarm of foreign DIDs that participate directly in EigenTrust
iterations and can influence local trust scores.

The design: mesh B gets a **synthetic DID** (`did:mesh:mesh-beta`) in
mesh A's `InteractionGraph`. This synthetic anchor has outgoing edges
to mesh B's DIDs (weighted by mesh B's EigenTrust scores) and incoming
edges from mesh A's T4 anchors (weighted by the discount factor). Trust
flows one-directionally: local → anchor → foreign. Foreign DIDs appear
as recipients of trust but can't redistribute it back to local DIDs.

This is the same principle as a firewall's DMZ — traffic flows in one
direction through a controlled chokepoint.

## The W-Scaling Problem

The interesting engineering problem was the discount factor. The governance
vote approves a `discountFactor` — say, 0.3 — meaning mesh A trusts mesh
B's assessments at 30% of local trust. But `InteractionGraph.addInteraction()`
uses `merge(to, value, Double::sum)`. A T4 anchor peer who's fulfilled 200
commitments has total outgoing weight W ≈ 200. A naive
`addInteraction(t4, anchor, 0.3)` gives the federation edge
0.3/200.3 ≈ 0.15% of trust flow after row-normalization. The discount
factor is practically inert.

The fix: scale the federation edge by the T4 anchor's existing outgoing
weight. `addInteraction(t4, anchor, discountFactor * W)` gives
`discountFactor / (1 + discountFactor)` after normalization — exactly
23% for a 0.3 discount, regardless of W. Claude caught that this requires
computing W from a clean graph (no stale federation edges from prior
cycles), which led to the two-pass clear-then-rebuild algorithm with
snapshotted W values.

## What the Credential Carries

The hybrid format was a first-principles derivation, not a pre-packaged
choice. The synthetic anchor constrains the credential to per-DID
scores (the graph takes scalars, not vectors). But the four trust
dimensions (integrity, competence, reliability, availability) carry
information that policy queries need — "does this foreign DID meet my
integrity threshold for compliance work?" So: composite EigenTrust
scores for the graph edges, trust vectors alongside for policy, mesh
metadata for normalization, and the Merkle chain head for staleness
detection.

The split audit trail is a deliberate consequence. Cross-mesh
commitments produce entries in both meshes' ledgers — neither has the
complete picture. This preserves ledger sovereignty while maintaining
distributed auditability.

## The State Machine

Federation has seven states beyond the initial proposal. The state
machine handles the bilateral handshake (both meshes must independently
vote), emergency suspension (T4 anchors can zero the discount factor
immediately for security incidents, with ratification required within
48 hours), and clean revocation with a grace period for in-flight work.

The emergency suspension path uses the existing trust penalty
infrastructure — a T4 anchor that triggers a false suspension receives
an integrity penalty via `BetaReputation.recordNegative()`, and
repeated false suspensions compound until the anchor falls below T4
threshold and loses the ability to suspend. Self-limiting without a
hard rate limit.

![Federation trust flow](images/2027-01-02-federation-trust-flow.svg)

## What Opens Up

Federation is bilateral by design — no transitive propagation. If mesh
A federates with mesh B and mesh B federates with mesh C, mesh A sees
nothing from mesh C. This is the correct security boundary, but it
means a consortium of N meshes needs N×(N-1)/2 bilateral votes. The
next issue (#585, Tor transport) handles the anonymity layer that
makes federation practical over the public internet.
