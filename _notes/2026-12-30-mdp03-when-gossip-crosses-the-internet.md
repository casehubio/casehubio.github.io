---
layout: post
title: "When Gossip Crosses the Internet"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, libp2p, gossipsub, transport, nat-traversal]
---

# When Gossip Crosses the Internet

Qhorus has had P2P gossip since Phase 2 — JGroups handles LAN and cloud
meshes with multicast and TCP. But JGroups was never designed for the
internet. Agents behind NATs, on home networks, across continents — none
of that works with UDP multicast or even TCP PING. Phase 6 adds the
second transport: jvm-libp2p, bringing GossipSub, Noise encryption, and
NAT traversal via Circuit Relay.

The interesting part wasn't the new transport itself. It was what had to
move before the new transport could exist.

## The Gossip Layer Was in the Wrong Place

The existing `GossipAdapter` — the class that serialises event log entries
into gossip envelopes and broadcasts them — lived in `p2p-jgroups`. Its
constructor took a `JGroupsTransport`. Not `TransportProvider`, the
interface. The concrete class.

Same for `AntiEntropyProtocol` — the periodic Merkle root exchange that
catches entries missed by gossip. It sat in `p2p-jgroups` despite having
zero JGroups imports. It was there by historical accident, not by
necessity.

Both had to move to `p2p-core` before a second transport could share them.
The `GossipAdapter` lift was the real refactoring: change the constructor
parameter from `JGroupsTransport` to `TransportProvider`, move the class
and its tests, delete the originals, verify every existing test still
passes. The `AntiEntropyProtocol` was a pure package move — IntelliJ
handled the import rewiring across `TwoNodeMeshIntegrationTest` and
everything else.

![Before and after the gossip lift](images/p2p-libp2p-before-after-gossip.svg)

The result: both JGroups and libp2p transports get gossip relay and
anti-entropy for free. No copy-paste, no parallel implementations.

## GossipSub Maps Cleanly to Channels

GossipSub is a pub/sub protocol with per-topic mesh management. Each
topic has its own set of eager and lazy peers, its own fan-out, its own
deduplication. The mapping to Qhorus channels was obvious: one GossipSub
topic per channel.

`peer.createChannel("project-alpha", APPEND)` → subscribe to topic
`qhorus/channel/project-alpha`. Leave the channel → unsubscribe. Peers
only receive entries for channels they've joined. The mesh control log
uses `qhorus/channel/control`.

![GossipSub topic-per-channel data flow](images/p2p-libp2p-gossipsub-flow.svg)

This is cleaner than the JGroups model, where `broadcast()` goes to the
entire cluster regardless of which channels the receiver has joined.
GossipSub gives us per-channel fan-out at the transport level.

## What jvm-libp2p Actually Looks Like from Java

The spec referenced jvm-libp2p 1.4.1. That version doesn't exist. The
latest is 1.3.5-RELEASE, published to Cloudsmith — not Maven Central.
Its transitive dependencies (`java-multibase`, `noise-java`) live on
JitPack and Consensys Artifacts respectively. Three repositories for one
library.

The API is Kotlin-first. `GossipRouter` has fourteen constructor
parameters with Kotlin default values — which Java can't access. The
synthetic `DefaultConstructorMarker` constructor is visible via `javap`
but not callable from javac. The workaround: `Gossip()` has a no-arg
constructor that creates its own router internally. One line instead of
fourteen nulls.

```java
Gossip gossip = new Gossip();
host = new HostBuilder(DefaultMode.Standard)
        .listen(listenAddress)
        .protocol(gossip)
        .build();
host.start().join();
publisher = gossip.createPublisher(privKey, 0L);
```

There's also a JDK 22 bug: the `--release 21` compiler flag crashes with
`"this.hashes" is null` when processing certain jvm-libp2p JARs through
the ct.sym file. The fix is `source/target` instead of `release` in the
module POM — an ugly workaround for a JDK bug in ZIP file handling.

Another surprise: no Kademlia DHT in jvm-libp2p 1.3.5. The spec assumed
DHT-based peer discovery. What's actually available is mDNS (LAN only —
already covered by JGroups) and direct bootstrap connections. Ongoing peer
discovery relies on the GossipSub mesh itself — when peers join topics,
the router tracks them. For internet-wide meshes, this means you need at
least one known bootstrap address. The same constraint as IPFS, Ethereum,
and BitTorrent.

## The Module

![P2P module layering with libp2p](images/p2p-libp2p-module-layering.svg)

`p2p-libp2p` sits at the same layer as `p2p-jgroups` — depends on
`p2p-core`, implements `TransportProvider` and `DiscoveryProvider`.
Two classes:

**`Libp2pTransport`** wraps a jvm-libp2p Host. `start()` creates the
Host with Noise encryption and yamux multiplexing (via
`DefaultMode.Standard`), sets up GossipSub, and subscribes to the control
topic. `broadcast()` publishes to the channel's GossipSub topic.
Incoming GossipSub messages are deserialized and forwarded to the message
handler — the same `Consumer<TransportMessage>` that JGroups uses.

**`Libp2pDiscovery`** connects to bootstrap peers on start, tracks
membership via `onPeerConnected`/`onPeerDisconnected` callbacks. If all
bootstrap peers are unreachable, it throws `IllegalStateException` — the
mesh can't form without at least one reachable peer.

The standalone builder auto-derives `Libp2pDiscovery` from
`Libp2pTransport` via the same reflection pattern used for JGroups. Add
`p2p-libp2p` to your classpath, pass a `Libp2pTransport` to the builder,
and discovery wires itself.

## What This Opens Up

Agents behind NATs can join the mesh. That's the headline — but the
structural change matters more. The gossip layer is now
transport-neutral. Adding a third transport (Netty custom, QUIC-only,
Tor) means implementing two interfaces and dropping the JAR on the
classpath. The gossip relay, anti-entropy, Merkle sync, event log
validation — all shared.

The review surfaced one real gap: `send()` for direct peer-to-peer
messages doesn't work yet. It publishes to a GossipSub topic that
nobody subscribes to. The fix is straightforward — libp2p's stream
multiplexing for point-to-point communication instead of GossipSub
topic hacks. Filed as #595.
