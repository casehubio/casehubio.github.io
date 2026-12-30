---
layout: post
title: "Two Formats Walk Into a Merge"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [crdt, replication, collections, type-system, java-generics]
---

# Two Formats Walk Into a Merge

The collection infrastructure had all the pieces. BetaReputation, TrustProjection, GSet, OrSet, LwwRegister — each with its own tests, each passing in isolation. `CrdtSidecarSerializer` could round-trip every CRDT type through deterministic binary serialization. `GossipReplicationStrategy` could broadcast changes and verify content hashes. `CollectionRegistry` could track collection metadata in the control log.

None of them talked to each other.

`handleRemoteChange()` — the method that runs when a peer's collection update arrives — had a one-line implementation: deserialize the incoming value, write it to the store. No CRDT merge. No signature verification. COLLECT semantic (add-wins set) and APPEND (grow-only set) silently lost elements on every concurrent update. The store just held whatever arrived last.

## The merge that broke at the wrong layer

The fix seemed straightforward: read the existing value from the store, deserialize both values as CRDT state, merge, write back. Three lines of logic in a switch on `CollectionSemantic`. Each semantic maps to a CRDT type — `LAST_WRITE` to `LwwRegister`, `COLLECT` to `OrSet`, `APPEND` to `GSet` — and each CRDT already has a correct `merge()` implementation.

The first attempt did this at the byte level: serialize the existing value through the `CollectionSerializer`, pass both byte arrays to `CrdtSidecarSerializer.deserializeOrSet()`, merge, serialize back. Clean, symmetrical, wrong.

The problem: two incompatible serialization formats operating at different layers. `CollectionSerializer` (the JSON layer) wraps `byte[]` values as base64 JSON strings for the wire format. `CrdtSidecarSerializer` (the CRDT layer) uses a compact binary format — length-prefixed DataOutputStream. When the merge code called `serializer.serializeValue(existingValue)`, it got JSON-encoded base64 bytes. When it passed those bytes to `CrdtSidecarSerializer.deserializeOrSet()`, it got an `EOFException` — the binary deserializer was reading a JSON string as a DataOutputStream frame.

![Where CRDT merge should happen](images/crdt-merge-layers.svg)

The fix was to move the merge one layer up — from byte arrays to domain values. Instead of serializing both sides to bytes and merging there, deserialize the incoming wire bytes back to `V` first, then merge at the value level. The store holds raw `V` values (not JSON-encoded bytes), so the existing value is already in the right format. The incoming value just needs JSON deserialization before the CRDT merge can operate.

## The generic type system says no

This creates a tension with Java generics. `ReplicatedCollectionImpl<K, V>` is parametric over the value type. For `LAST_WRITE`, `V` might be `String`. For `COLLECT` and `APPEND`, `V` is `byte[]` — serialized CRDT state that the application manages explicitly.

The merge method needs to know that `V` is `byte[]` for COLLECT/APPEND so it can pass values to `CrdtSidecarSerializer`. But the generic contract says `V` could be anything. The solution is an unchecked cast:

```java
return switch (descriptor.semantic()) {
    case LAST_WRITE -> mergeLww(key, existingValue, incomingValue, event);
    case COLLECT -> (V) mergeOrSet((byte[]) existingValue, (byte[]) incomingValue);
    case APPEND -> (V) mergeGSet((byte[]) existingValue, (byte[]) incomingValue);
};
```

If someone creates a COLLECT collection with `V = String`, they get a `ClassCastException` at runtime. This is the right trade-off. The alternative — separate builder paths that enforce `V = byte[]` at compile time for COLLECT/APPEND — would split the builder API into two parallel hierarchies for a constraint that belongs at the semantic level, not the type level. The cast is a sharp edge, but it's one edge in a place where the invariant is documented and testable.

![Semantic-aware merge dispatch](images/crdt-semantic-dispatch.svg)

## LWW needs the clock, but the interface hides it

A subtlety with `LAST_WRITE`: the merge needs to compare HLC timestamps to decide which value wins. The incoming `CollectionEvent` interface doesn't expose `hlc()` — only the concrete `CollectionChange` record does. The merge has to cast the event to `CollectionChange` to access the timestamp. This is safe because `CollectionChange` is the only implementation, but it means the merge path knows more about the wire format than the interface suggests.

The local side has a parallel problem. `put()` generates an HLC but doesn't store it anywhere the merge can find it. I added a `ConcurrentHashMap<K, HybridLogicalClock>` that records the last-write timestamp per key. When a remote change arrives, `mergeLww` creates two `LwwRegister` instances — one with the local HLC and value, one with the remote — and delegates to `LwwRegister.merge()`. The register's tiebreak chain is HLC comparison, then `agentDid` lexicographic, then `String.valueOf(value)`.

## Why property tests matter here

Commutativity is the contract that makes replicated collections work: Peer A receiving B's changes and Peer B receiving A's changes must converge to the same state regardless of arrival order. If `merge(a, b)` doesn't equal `merge(b, a)` for even one pair of inputs, peers diverge permanently with no error.

Hand-written tests verify specific scenarios. Property-based tests with jqwik verify the algebraic contract across a thousand random inputs — including edges that wouldn't occur to a human writing test cases. Empty sets, identical timestamps with different DIDs, single-element sets merging with multi-element sets. The property test for OrSet commutativity found nothing surprising in this implementation, but that's the point. The interesting result from a property test is silence.

## What's left unwired

Anti-entropy sync — the `ChunkedSyncProtocol<CollectionSnapshotEntry>` that lets peers recover from missed gossip messages — is deferred. The protocol infrastructure exists and `CollectionSnapshotEntry` implements `Hashable`, but wiring it requires snapshot building from live collections and a request/response flow through the transport layer. The in-flight data path works now. Partition recovery comes next.
