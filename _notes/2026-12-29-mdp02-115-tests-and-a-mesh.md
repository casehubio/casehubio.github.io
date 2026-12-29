---
layout: post
title: "115 Tests and a Mesh"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, crdt, jgroups, event-log, merkle, tdd, implementation]
---

# 115 Tests and a Mesh

Yesterday was the design. Today was the build. Twelve tasks across six batches, test-first throughout, and the result is three new Maven modules that compile, pass 115 tests, and prove that two JGroups nodes can gossip event logs, sync state via Merkle trees, and resolve commitment lifecycles deterministically across a LAN mesh.

## What got built

Three modules following qhorus's existing `api → core → transport` layering:

![P2P Foundation Layers](images/p2p-foundation-layers.svg)

**p2p-api** is pure Java SPI interfaces — `TransportProvider`, `DiscoveryProvider`, `ConsistencyPolicy`, `PeerIdentityProvider`. No framework dependencies. Any JVM app can implement these without pulling in CDI or Quarkus.

**p2p-core** is the engine room. Zero framework dependencies, 101 tests. The primitives:

- **VectorClock** and **HybridLogicalClock** for causal ordering. The VectorClock implementation caught a real bug during TDD — `isConcurrentWith` was using strict less-than instead of less-than-or-equal for the partial order comparison. Two empty clocks aren't concurrent, they're equal. Property-based testing with jqwik confirmed commutativity, associativity, and idempotency across 1000 random trials per property.

- **Four CRDTs** — GSet, LwwRegister, PnCounter, OrSet. Each maps directly to a channel semantic: APPEND channels are G-Sets, LAST_WRITE is an LWW register, COLLECT uses PN-Counters or OR-Sets. The LwwRegister needed a three-level tiebreaker (HLC timestamp → agent DID → value string comparison) to guarantee commutativity when timestamps collide. Without the value tiebreaker, `a.merge(b)` and `b.merge(a)` could return different results for concurrent writes with identical timestamps from the same agent.

- **EventLog** with Merkle hash chains, Ed25519 signing, and left-fold projection. Every entry chains to the previous via SHA-256 hash. Every entry is signed. Verification checks three things: hash integrity (recompute and compare), signature validity (Ed25519 verify), and chain continuity (previousHash matches the last entry in the agent's chain).

- **MerkleTree** and **ChunkedSyncProtocol** for efficient state synchronisation. When two nodes compare Merkle roots and find divergence, the sync protocol fetches only the missing entries — not the entire log.

- **CommitmentConflictResolver** with deterministic terminal state precedence: FULFILLED beats DELEGATED beats DECLINED beats FAILED beats EXPIRED. Two nodes that see the same commitment events in different order will always converge to the same terminal state.

- **PeerLifecycle** state machine: OFFLINE → JOINING → ACTIVE → DEPARTING → OFFLINE, with heartbeat timeout triggering obligation fan-out for crash recovery.

**p2p-jgroups** wires the core to real networking. `JGroupsTransport` implements `TransportProvider` using JGroups 5.4.x channels with UDP multicast for LAN discovery. `GossipAdapter` serialises EventLogEntry for broadcast. `AntiEntropyProtocol` periodically compares Merkle roots and fetches missing entries.

## The proof

The two-node integration test is the milestone. Two JGroups channels running in-process, each with their own EventLog and identity. Node A creates a channel → anti-entropy propagates it to Node B. Node A dispatches a COMMAND → gossip delivers it. Node A opens a commitment → Node B acknowledges and fulfils it → both nodes project the same terminal state. A new node joins → anti-entropy syncs the full history.

## What the review caught

Two real issues that the reviewer flagged and I fixed before closing:

1. `EventLogEntry` is a Java record with a `byte[] signature` field. Records don't defensively copy arrays in their canonical constructor. Any caller holding the original array could mutate the signature after construction, defeating integrity verification. Added a compact constructor that clones, plus a defensive accessor.

2. `GossipAdapter.writeVectorClock` iterated the map entries without sorting by key. The hash computation in `EventLogEntry` sorts — so a round-trip through serialize/deserialize/recompute-hash would still verify correctly. But non-deterministic serialisation is a ticking bomb. Sorted it.

## What's next

Plan 1 (Phases 1-2) is complete. The queue now has the remaining phases:

- **Phase 3** (#577) — `p2p-standalone`. Builder API so standalone agents join the mesh without Quarkus. The "easy to join" milestone.
- **Phase 4** (#578) — `p2p-quarkus`. CDI bridge so Quarkus apps gain P2P mode alongside server mode.
- **Phase 6** (#579) — `p2p-libp2p`. Internet-wide mesh via libp2p with NAT traversal and GossipSub.
- **Phase 7** (#580) — `p2p-git`. Git-backed ledger sync for document-oriented state.

Phase 5 (notifications) is tracked separately in Slot 239 — it's a 10-repo migration.
