---
layout: post
title: "The Shared State Layer That Was Already There"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, replication, spi, crdt, gossip, architecture]
series: issue-580-p2p-git-backed-ledger-sync
---

# The Shared State Layer That Was Already There

Issue #580 started life as "Git-backed ledger sync" — Phase 7 of the P2P foundation. The spec envisioned a Git repository as content-addressed storage for playbooks, case libraries, and config. Three design questions were gated before implementation: how does a peer discover which Git repo backs a channel? How do concurrent pushes work? Who holds the remote?

None of those questions were the right ones. The session reframed the problem three times before the design settled, and what came out the other side was a different beast entirely.

## The ledger shouldn't own playbooks

The first pivot was scope. The foundation spec placed Git sync under `LedgerSyncStrategy` — a pluggable strategy for syncing the Merkle-chained event log. But the event log carries signed, causally-ordered coordination events: messages, commitments, speech acts. Each entry has a vector clock, a DID signature, and a content-addressed hash.

Playbooks are documents. Config is key-value pairs. Database rows are structured records. Forcing them into `EventLogEntry` would be a category error — they don't have vector clocks or speech-act types.

What they need is accountability *about* them, not accountability *as* them. The ledger records "agent X changed playbook Y at time Z, here's the content hash." The actual content lives elsewhere. Two layers, two concerns: the event log tracks who did what; the data store holds what was done.

## Git needs a server

The second pivot was the default implementation. Git is content-addressed, versioned, and has built-in merge — an attractive fit. But every Git workflow needs a remote. GitHub, GitLab, a bare repo on a relay — something has to hold the upstream. That's a server, which contradicts the P2P vision of "connect to a mesh ID and go."

We searched for alternatives. IPFS is fully decentralised but adds an external daemon. Infinispan uses JGroups (our existing transport) but its replicated mode caps at ~10 nodes — and that's synchronous replication, not gossip. No production-ready Java library exists that combines gossip-based data replication with CRDT conflict resolution as an embeddable component.

The gossip transport we already have handles epidemic propagation. The CRDTs in `p2p-core` — `LwwRegister`, `PnCounter`, `OrSet`, `GSet` — handle conflict resolution. The `ChunkedSyncProtocol` handles initial state transfer for joining peers. The building blocks for a replicated data store were already in the codebase, used by the event log. They just needed a different content model on top.

![Replicated collection architecture](images/2026-12-30-mdp01-collection-architecture.svg)

## Two axes, independently pluggable

The design that emerged has two extension points that compose via a `ReplicatedCollection`:

**LocalStore** — where data lands on each peer. Filesystem (`FolderStore`), in-memory map (`KeyValueStore`), Git repo (`GitStore`), or a future database store. Some stores are self-replicating: `GitStore` handles its own sync via push/pull and doesn't need an external replication strategy.

**ReplicationStrategy** — how changes move between peers. Gossip is the default (fully decentralised, O(log n) convergence, no server). Infinispan is an option for teams that want strong consistency in small clusters. Self-replicating stores skip this entirely.

Each collection declares both at creation time. A single mesh can run multiple combinations simultaneously — playbooks on the filesystem with gossip replication, compliance templates in Git with self-replication, counters in memory with gossip, all coexisting.

![Per-collection strategy selection](images/2026-12-30-mdp01-strategy-selection.svg)

## Reactive notifications make it a blackboard

The notification model is what makes this more than a replicated key-value store. `CollectionListener` fires `onChanged(key, value, origin)` whenever data arrives — from a local write, gossip delivery, or external source (like a human editing a Git repo). Agents subscribe to collections and react to changes. This is the blackboard pattern: agents write knowledge to shared state, other agents react.

Engine already has a blackboard model backed by a database. The replicated collection SPI provides a P2P alternative — same reactive contract, no server required. The integration is engine-side: a `BlackboardCollectionStore` wrapping a gossip-replicated `KeyValueStore`.

Conflict resolution reuses the vocabulary agents already know from channels: `LAST_WRITE` (latest HLC wins), `COLLECT` (CRDT merge), `APPEND` (grow-only set). A dedicated `CollectionSemantic` enum carries just these three — the channel-specific semantics (`BARRIER`, `EPHEMERAL`, `BROADCAST`) don't apply to persistent data stores.

![Reactive notification flow](images/2026-12-30-mdp01-reactive-flow.svg)

## What was already there

The most satisfying part of this design: almost nothing needs to be built from scratch. The gossip transport, the CRDT types, the Merkle tree comparison, the chunked sync protocol, the semantic-to-strategy mapping — all exist in `p2p-core`. The replicated collection layer is a coordination shell around existing infrastructure, not a new replication engine.

What *is* new: the `ReplicatedCollection` SPI interfaces in `p2p-api`, the `GossipReplicationStrategy` wiring in `p2p-core`, the `FolderStore` and `KeyValueStore` implementations, the accountability bridge posting `DATA` domain events to the event log, the `GitStore` in a new `p2p-git` module, and the subscription/selective-replication protocol. Meaningful work, but building on proven foundations.
