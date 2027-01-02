---
layout: post
title: "Testing a Mesh Without the Mesh"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, testing, simulation, distributed-systems, anti-entropy, equivocation]
series: issue-608-p2p-mesh-e2e-verification
---

# Testing a Mesh Without the Mesh

The P2P mesh has thirty-odd modules, unit tests for every component, and two integration tests that prove two peers can exchange messages via JGroups in a single JVM. What it doesn't have is any evidence that three or more peers converge after a network partition. Or that equivocation detection works across a real gossip path. Or that sybil farming produces lower trust scores than honest interaction.

These are the properties that matter for a production mesh — and none of them are testable with unit tests or two-peer integration tests.

## The simulator idea

The insight is that most distributed system bugs are algorithmic, not infrastructural. A CAS failure, a broken hash chain, a merge conflict in a CRDT — these don't care whether the message arrived over JGroups multicast or a shared ArrayList. What matters is the sequence of operations and the state each peer sees.

So instead of standing up real JVMs with real network stacks, we built a `SimulatedNetwork` that wraps N real `QhorusPeer` instances with fake transport and discovery. Each peer's `SimulatedTransport` puts broadcast messages into an outbox. The network's `deliverAll()` drains every outbox and delivers to every connected peer, synchronously, deterministically, in a single thread. No sleeps, no latches, no race conditions in the test harness itself.

![SimulatedNetwork architecture](images/simulated-network-architecture.svg)

The key control methods:

- **`deliverAll()`** — flush all pending gossip. After this call, every message that was broadcast has been delivered to every connected peer. Deterministic.
- **`partition(name)`** / **`heal(name)`** — toggle a peer's connectivity. Partitioned peers' messages are silently dropped.
- **`runAntiEntropy(channel)`** — trigger the sync protocol between all connected peer pairs. Uses the real `AntiEntropyProtocol` on the real `EventLog` instances.
- **`assertConverged(channel)`** — compare `EventLog.causalOrder()` across all connected peers. Every entry hash must match, in order.

## The chain break

The first real surprise came from partition testing. The test was straightforward: partition a peer, have another peer send messages, heal the partition, send more messages, verify the healed peer has everything.

It didn't work. After healing, the newly sent messages were rejected by the healed peer's EventLog.

The reason: each entry in the EventLog chains from the previous entry's hash. When Alice sends during a partition, her chain advances: E1 → E2 → E3. Eve, partitioned, still has only E1. When Eve heals and receives E4 (chained from E3), she rejects it — she doesn't have E3. The chain is broken.

![Partition, heal, and convergence via anti-entropy](images/partition-heal-convergence.svg)

This is exactly what anti-entropy is for. After a partition heals, gossip alone can't catch up a peer that missed entries — the hash chain makes each new entry depend on having received every prior one. `runAntiEntropy()` directly exchanges EventLog state between peer pairs, filling the gap. The test now partitions, diverges, heals, runs anti-entropy, and verifies convergence. The sequence matters.

## The equivocation detection subtlety

The equivocation test tripped us up for a different reason. An equivocating peer creates two entries with the same `previousHash` — a fork in their hash chain. The EventLog detects this when it receives the second fork.

The detection algorithm walks the existing chain looking for an entry whose hash matches the new entry's `previousHash`. If found, and a subsequent entry already exists with a different hash, that's equivocation — two different entries branching from the same point.

The subtlety: if you fork from the **tip** of the chain (the most recent entry), there's no subsequent entry to conflict with. The detection algorithm sees a valid continuation, not a fork. To trigger detection, the fork must come from a **middle** entry — one that already has a successor.

![Equivocation detection: fork point matters](images/equivocation-fork-detection.svg)

This isn't a bug in the detection algorithm. It's an inherent property of append-only hash chains — you can only detect equivocation when you've already seen the legitimate continuation. A fork from the tip is indistinguishable from a normal append until the real next entry arrives. The test needed to fork from E1 (where E2 already follows) rather than from E2 (the tip).

## What the scenarios prove

Nine scenarios covering all nine correctness properties:

| Scenario | What it proves |
|----------|---------------|
| Sequential gossip (3 peers) | Transport delivery, gossip fan-out, causal ordering |
| Concurrent writes (3 peers) | All peers converge with all entries despite concurrent broadcasts |
| Partition/heal (5 peers) | Anti-entropy fills gaps after network partition |
| Commitment lifecycle (3 peers) | OPEN → ACKNOWLEDGED → FULFILLED visible on obligor, obligee, and observer |
| Equivocation (4 peers) | Forked chain detected by all peers; proof recorded in control log |
| Sybil resistance (4 peers) | Peers farming trust with a single counterparty have lower diversity scores |
| Collection CRDT (3 peers) | Concurrent LWW puts from different peers converge after gossip |
| Channel lifecycle (3 peers) | Command and response entries propagate to all joined peers |
| Tampered entry (3 peers) | Entry signed with wrong key rejected by all peers |

The entire suite runs in under a second. That's the point of simulation — algorithmic bugs surface in microseconds, not minutes. When Level 2 (multi-process) and Level 3 (containers) arrive, they'll prove the serialisation and transport layers work. The simulator already proved the algorithms are sound.

## What's next

Phase 2 adds jqwik property-based testing — random operation sequences on random topologies, verifying convergence invariants hold over millions of iterations. The simulator infrastructure handles it; the scenarios just get more creative.
