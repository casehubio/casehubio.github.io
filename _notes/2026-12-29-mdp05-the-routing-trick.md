---
layout: post
title: "The Routing Trick"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, quarkus, cdi, spi, dual-mode]
series: issue-578-p2p-quarkus-p2p-mode
---

# The Routing Trick

*Continues from [Same Channel, Different Universe](2026-12-29-mdp04-same-channel-different-universe.md) — which designed Phase 4. This entry covers what happened when the design met code.*

The design spec for Phase 4 proposed something that sounds simple and isn't: a single Quarkus app that hosts both PostgreSQL-backed server channels and in-memory P2P channels, with the same MCP tools and REST API routing transparently between them. The topology decision lives on the channel, not the node.

That phrase — "per-channel, not per-node" — is the whole trick. The Phase 2 foundation spec actually said cluster and P2P were "mutually exclusive on a single node." Phase 4 revises that. A channel named `ops-tasks` can be a PostgreSQL-backed server channel with full JPA persistence while `local-mesh` runs as an in-memory P2P channel with gossip replication. Same app. Same dispatch call. Different universe underneath.

## Three Interfaces, Not One

The first decision that shapes everything downstream: the unified SPI decomposes into three interfaces, not a single fat service.

```java
public interface ChannelDispatchService {
    void dispatch(UUID channelId, MessageType type, String content,
                  String sender, String target, String correlationId,
                  Map<String, String> metadata);
    void subscribe(UUID channelId, Consumer<ChannelEvent> listener);
    void unsubscribe(UUID channelId, Consumer<ChannelEvent> listener);
}
```

`ChannelDispatchService` for sending messages. `ChannelLifecycleService` for creating, joining, leaving, and closing channels. `ChannelQueryService` for resolving channels, reading history, and checking commitment state. Each has its own implementation per topology, its own routing wrapper, its own test suite.

The alternative was one big `ChannelService` with everything. I rejected it because the server-side delegation patterns differ sharply between dispatch (maps to `MessageService`), lifecycle (maps to `ChannelService` + `ChannelGateway`), and query (maps to stores + `CommitmentService`). A single wrapper would have been a god class doing three different kinds of translation.

## The CDI Override Chain

This is where Quarkus earns its keep. The wiring pattern uses three layers:

![CDI override chain — zero-config activation](images/cdi-override-chain.svg)

**Server-only mode:** `ServerChannelDispatchService`, `ServerChannelLifecycleService`, and `ServerChannelQueryService` are annotated `@DefaultBean @ServerMode`. If `p2p-quarkus` isn't on the classpath, these are the only implementations. Existing apps change nothing.

**Dual mode:** Adding `casehub-qhorus-p2p-quarkus` as a dependency brings in `@Alternative @Priority(1)` routing wrappers that override the defaults. The routing wrappers inject both the `@ServerMode` and `@P2PMode` implementations, then delegate based on a `ChannelTopologyRegistry` lookup.

Zero configuration. Zero code changes. Classpath presence activates dual mode.

## The Routing Decision

Every dispatch, subscribe, history query, and lifecycle operation passes through the same decision point: what topology does this channel have?

![ChannelTopologyRegistry — the routing decision](images/topology-registry.svg)

The `ChannelTopologyRegistry` is a `ConcurrentHashMap<UUID, Entry>` that maps channel IDs to their topology. It gets populated from two sources at startup: JPA channels register as `SERVER`, P2P channels from `QhorusPeer.channels()` register as `P2P`. New channels register when created through `RoutingChannelLifecycleService.findOrCreate()`.

The routing wrappers are thin — a `switch` on `topologyRegistry.topology(channelId)` and a delegation call. The interesting part is that the `ChannelTopology` enum is a parameter to `findOrCreate`, not a configuration flag. Each channel gets its topology at creation time, and it's immutable from there.

## Bridging Two Worlds

The P2P implementations are where the translation happens. `P2PChannelDispatchService` takes a `MessageType`-based dispatch call and maps it to the right `P2PChannel` method:

```java
switch (type) {
    case COMMAND -> channel.sendCommand(target, content);
    case QUERY -> channel.sendQuery(target, content);
    case RESPONSE -> channel.respond(correlationId, content);
    case STATUS -> channel.sendStatus(correlationId, content);
    case DECLINE -> channel.decline(correlationId, content);
    default -> channel.dispatch(EventDomain.MESSAGE, type.name(), content);
}
```

The server wrapper does the inverse: maps the simplified SPI parameters to a `MessageDispatch` builder call with its dozen-plus fields (most defaulted to null). The SPI is deliberately minimal — seven parameters cover what the server needs sixteen fields to express.

![Dual-mode dispatch — routing by channel topology](images/dual-mode-dispatch.svg)

## A Clean Record Change

One prerequisite surprised me by how cleanly it went. `ChannelCreatedEvent` — the record that tracks P2P channel creation — needed a UUID field for the topology registry. I changed a three-field record to four:

```java
public record ChannelCreatedEvent(UUID channelId, String channelName,
                                   ChannelSemantic semantic, String creatorDid) {}
```

Every place that constructs this record is inside `ChannelRegistry` — exactly two call sites. The change propagated cleanly across all existing tests with zero failures. When you get the information hiding right, record shape changes become local edits rather than cross-cutting migrations.

## What's Left

Health checks, metrics, the dual-mode integration test, and migrating the existing MCP tools and REST endpoints to use the new unified SPIs. That's the last batch — the one that proves the whole thing works end-to-end. The subscriber notification wiring is also deferred: the subscribe/unsubscribe methods store listeners but don't yet fire them from the observer pipeline. Connecting that plumbing is an integration concern, not an SPI concern.

The architectural bet is now testable: does a `@QuarkusTest` with both topologies active route messages correctly and maintain isolation? That's the next session's job.
