---
layout: post
title: "Same Channel, Different Universe"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, design, spi, cdi, quarkus]
series: issue-578-p2p-quarkus-p2p-mode
---

# Same Channel, Different Universe

Phases 1-3 built the P2P stack from the ground up — event logs, vector clocks, Merkle chains, JGroups gossip, the standalone `QhorusPeer` builder. All of it framework-free. Phase 4 is the bridge: take everything that standalone delivers and wire it into a running Quarkus application so that server-mode PostgreSQL channels and P2P gossip channels coexist in the same JVM, behind the same API.

The design question that shapes everything else: should consumers know which topology they're talking to?

## The Topology Problem

The existing Qhorus server-mode has a clear dispatch path. `MessageService` persists to JPA, `ChannelGateway` fans out to backends, `DispatchGate` enforces protocols. It works, and it's deeply coupled to PostgreSQL. The standalone P2P layer has its own dispatch path — `P2PChannel` appends to an in-memory `EventLog`, gossips via JGroups, enforces protocols through `P2PProtocolEnforcer`. Same speech acts, same commitment lifecycle, completely different plumbing.

The straightforward approach would be to let consumers inject `QhorusPeer` directly alongside `MessageService` and handle the routing themselves. Every MCP tool, every REST endpoint, every CDI observer would need an `if (isP2P) { ... } else { ... }` branch. That's not an integration — it's a tax on every consumer that grows with every new topology.

![Routing architecture — unified dispatch SPI](images/2026-12-29-mdp04-routing-architecture.svg)

## One SPI, Two Stacks

We landed on three new interfaces in the `api` module — `ChannelDispatchService`, `ChannelLifecycleService`, `ChannelQueryService`. Each has a server implementation (wrapping existing services) and a P2P implementation (wrapping `QhorusPeer`). A routing wrapper delegates based on the channel's topology.

The routing wrapper is an `@Alternative @Priority(1)` CDI bean. When `p2p-quarkus` is on the classpath, it replaces the `@DefaultBean` server implementations automatically. When it's not, consumers get server impls directly — no code change, no config change, nothing breaks.

![CDI activation — classpath determines bean resolution](images/2026-12-29-mdp04-cdi-activation.svg)

Classpath presence is the activation gate. No `@IfBuildProperty`, no runtime toggle. Including the dependency means you want P2P. This avoids a subtle CDI failure that the design review caught: if `@IfBuildProperty` gated only the `QhorusPeer` producer but not the routing beans, disabling P2P at build time would leave the routing beans active with unsatisfied injection points. The whole module activates together, or not at all.

A consumer dispatching a message writes:

```java
@Inject ChannelDispatchService dispatch;

dispatch.dispatch(channelId, MessageType.COMMAND, 
    "Review the security audit", sender, target, 
    correlationId, Map.of());
```

Whether that channel lives in PostgreSQL or in a gossip mesh is invisible. The `ChannelTopologyRegistry` — an in-memory map populated at startup from both the JPA store and the P2P `ChannelRegistry` — makes the routing decision.

## The UUID Gap Nobody Saw

The spec sailed through eight design decisions without controversy. Then the design review found something we'd missed: P2P channels had no UUIDs.

The entire SPI uses `UUID channelId` as the primary key — consistent with server mode, where every channel has a database-assigned UUID. But `ChannelCreatedEvent` in `p2p-core` was `record ChannelCreatedEvent(String channelName, ChannelSemantic semantic, String creatorDid)`. No UUID. The `ChannelRegistry` was keyed by String name. `P2PChannel` stored its identity as a String.

Every P2P service implementation — dispatch, lifecycle, query — would have needed to somehow map a UUID to a channel name to reach `QhorusPeer`, which only speaks names. The routing layer would have failed at the first call.

![Channel identity resolution — UUID → topology → dispatch](images/2026-12-29-mdp04-channel-identity.svg)

The fix is straightforward: `ChannelCreatedEvent` gains a `UUID channelId` field, `ChannelRegistry` generates one at creation and indexes by both UUID and name, and the `ChannelTopologyRegistry` stores both mappings. But straightforward fixes are only straightforward when you find the gap before implementation. This one would have surfaced as a cascade of compile errors across six classes — the kind of thing that eats a session while you're wondering why the design felt right.

## Per-Channel, Not Per-Node

The foundation spec stated that cluster mode and P2P mode are "mutually exclusive on a single node." That made sense when the design assumed separate processes for hybrid topology — central nodes run server mode, edge peers run P2P mode, and a relay bridges them.

Phase 4 changes the model. A single Quarkus app hosts both topologies simultaneously. The channel creator picks `ChannelTopology.SERVER` or `ChannelTopology.P2P` at creation time, and each channel routes to its own stack. The constraint is now per-channel, not per-node. `ClusterManager` governs server channels; `ConsistencyPolicy` governs P2P channels. They operate in separate activation paths and don't interfere.

![Dual-mode topology — per-channel routing in one JVM](images/2026-12-29-mdp04-dual-mode.svg)

This is a genuine revision to the foundation spec, not a reinterpretation. The relay bridge adapter (server-to-P2P bridging across separate processes) remains a separate design concern. What Phase 4 adds is same-process coexistence — and that's what makes the unified SPI useful.

## Two Complete Stacks, No Shared Plumbing

One decision that proved critical: P2P channels bypass the server-mode dispatch pipeline entirely. No `DispatchGate`, no `MessageService`, no JPA persistence, no ledger. The P2P event log IS the record. Each topology owns its full stack from protocol enforcement down to storage.

![Dispatch path separation — server and P2P never cross](images/2026-12-29-mdp04-dispatch-paths.svg)

The alternative — routing P2P channels through the existing pipeline with a `GossipChannelBackend` — would have required `MessageService` to work without JPA, observers to work without DB triggers, and delivery tracking to work without PostgreSQL. That's not integration; it's rewriting the server stack to be storage-agnostic, which is a different project entirely.

The trade-off is real: features that work on server channels (delivery guarantees, `MessageObserver` push, ledger integration) don't automatically work on P2P channels. P2P channels get their own observation mechanism through `EventLog` listeners and gossip. A consumer who needs delivery guarantees uses a server channel. A consumer who needs ad-hoc mesh coordination uses a P2P channel. The topology choice is the architecture decision — the SPI just hides the plumbing.

The implementation breaks into six batches across fourteen tasks. Foundation types first, then server wrappers, P2P implementations, routing and CDI wiring, health and integration testing, and finally migrating MCP tools and REST endpoints to the unified SPIs. Each batch is a safe wrap point — compiles, tests pass, another session can pick up from there.
