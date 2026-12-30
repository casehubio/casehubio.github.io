---
layout: post
title: "The Infrastructure You Already Have"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, collections, crdt, architecture, replication]
series: issue-580-p2p-git-backed-ledger-sync
---

# The Infrastructure You Already Have

The previous entry covered the design — reframing "Git-backed ledger sync" into a replicated shared state SPI. This one is about what happened when we built it: how the two-axis decomposition composed naturally from infrastructure that already existed, and the one small refactoring that unlocked it.

The spec was 1095 lines. The implementation was 13 commits across five modules. The interesting part is what we *didn't* have to build.

## The composition that worked

The core design decision was splitting collections into two independent axes: *where* data lands (`LocalStore`) and *how* changes move between peers (`ReplicationStrategy`). Each axis is a single interface with a few implementations.

![Two-axis composition](images/2026-12-30-mdp02-two-axis-composition.svg)

What made this work in practice is that both axes plugged into existing infrastructure without adaptation. `FolderStore` is 78 lines — atomic write via temp file and `rename(2)`, a `CopyOnWriteArrayList` of listeners, and that's it. `KeyValueStore` is a `ConcurrentHashMap` with the same listener pattern. Neither knows anything about replication, CRDTs, or gossip. They're pure local stores.

On the replication side, `GossipReplicationStrategy` wraps a `CollectionChange` in a `CollectionEnvelope` and calls `transport.broadcast()` — the same `TransportProvider` the event log already uses. No new transport layer. No new network code. The gossip infrastructure built for event log replication carries collection changes as a different message type on the same wire.

The CRDTs were already there too. `LwwRegister`, `GSet`, `OrSet` — all built and property-tested during earlier phases. `CrdtSidecarSerializer` serializes their state in canonical byte order (lexicographic keys, sorted tags) so that two peers arriving at the same logical state via different merge paths produce identical sidecar bytes. That determinism is what makes Merkle-based anti-entropy work without false positives.

## The generalization that mattered

The one piece of real refactoring: `ChunkedSyncProtocol` and `MerkleTree` were hardcoded to `EventLogEntry`. The event log uses them for torrent-style initial sync — Merkle root comparison to find what's missing, chunked download of the gap.

Collections need the same protocol but with different content. Event log entries are chain-ordered (each hash depends on its predecessor). Collection entries are unordered — `(key, SHA-256(crdtState))` leaves sorted for deterministic roots.

![Generalized sync protocol](images/2026-12-30-mdp02-generalized-sync.svg)

The fix was a `Hashable` interface with one method — `MerkleHash hash()` — and type parameters on the classes that used it. `EventLogEntry` already had `hash()`; adding `implements Hashable` was the only change to it. `MerkleTree<T extends Hashable>`, `ChunkedSyncProtocol<T extends Hashable>`, `SyncResponse<T>` — mechanical generalization, identical protocol behaviour. `AntiEntropyProtocol` in `p2p-jgroups` picked up the `<EventLogEntry>` type parameter and kept working.

Seven files changed, the diff was mostly replacing `EventLogEntry` with `T`. But the effect is that collection sync, when it's fully wired, reuses the same Merkle comparison and chunked transfer logic the event log has been using since Phase 1.

## What the review surfaced

The reviewer caught a real bug: `ReplicatedCollectionImpl.put()` was double-notifying listeners on self-replicating stores. `store.write()` triggers the `registerChangeListener` callback (EXTERNAL origin), then `put()` itself calls `notifyListeners()` (LOCAL origin). Same write, two notifications with different origins. The fix was a `volatile boolean inLocalWrite` guard — suppress the callback during the local write path, let it fire only for genuinely external changes detected by fetch.

The reviewer also identified the gap between scaffolding and wiring. `CrdtSidecarSerializer` exists and passes its canonical-ordering tests, but nothing calls it from the production write path. `CollectionRegistry` is constructed but collections aren't registered through it. `GossipReplicationStrategy` works in isolation but isn't connected to `MessageDispatcher` for incoming messages. These are real gaps — the SPI surface and the transport infrastructure are solid, but the CRDT merge path and the full wiring between components are the next layer of work.

## The shape of what's left

The collection SPI is a usable foundation. You can create a `KeyValueStore`-backed collection, write to it, subscribe to changes, and get local CRDT-semantic conflict resolution. The gossip replication path works for outbound propagation. The accountability chain posts DATA events to the event log for audited collections. `GitStore` creates commits with DID-encoded author emails and passes the full `LocalStore` contract.

What's not yet connected: the CRDT merge-on-receive path (incoming changes overwrite rather than merge), signature verification on incoming gossip, the collection registry wiring, and the convergence notification timer. These are follow-up issues, not architectural gaps — the interfaces are right, the implementations need completing
