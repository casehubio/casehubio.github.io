---
layout: post
title: "The DefaultBean Gap"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, quarkus, cdi, health, metrics, identity]
series: issue-578-p2p-quarkus-p2p-mode
---

# The DefaultBean Gap

*Continues from [The Routing Trick](2026-12-29-mdp05-the-routing-trick.md) — which built the routing wrappers and CDI producers. This entry covers what happened when we tried to use them from outside the P2P module.*

The routing trick worked. `@DefaultBean @ServerMode` on the server impls, `@Alternative @Priority(1)` on the routing wrappers — classpath presence determines which one CDI injects. Clean, transparent, zero configuration. The previous session proved it with unit tests for every component.

This session's job was finishing the remaining four tasks: health checks and metrics, a dual-mode integration test, REST endpoint migration, and system verification. The health and metrics work was straightforward — two `@Readiness` health checks and a Micrometer gauge registration, nothing that would surprise anyone who's written a Quarkus health check before. The interesting parts came from the integration test and the REST migration.

![P2P Health and Metrics Stack](images/health-metrics-stack.svg)

## The integration test that couldn't boot

The dual-mode integration test needed a `@QuarkusTest` with both topologies active. The server implementations live in `runtime-core`, which has a `MessageService` with thirty constructor parameters and a dependency chain that pulls in half the platform. Standing up the entire server stack for a test that just verifies routing and CDI wiring would be absurd.

We wrote lightweight stubs — in-memory `@ServerMode` implementations as inner classes of the test. `StubServerLifecycleService` tracks channels in a `ConcurrentHashMap`. `StubServerDispatchService` records dispatches. No JPA, no database, no message service. The routing wrappers don't care what the underlying implementation does — they just route by topology.

Getting the Quarkus container to boot required three things nobody tells you upfront. First, `quarkus.hibernate-orm.enabled=false` — JPA entity classes from transitive dependencies trigger datasource validation even when you don't use them. Second, `quarkus.arc.exclude-types` with six glob patterns to suppress the runtime-core beans whose dependencies we can't satisfy. Third, a fix to `QhorusPeerProducer` — `PeerIdentity` is a Java record, and records can't be proxied for `@ApplicationScoped` scope. `@Singleton` works because it doesn't need a client proxy.

Once it booted, six integration tests verified what the unit tests couldn't: that CDI qualifier resolution, `@Alternative` priority, and the topology registry compose correctly in a live container. The routing wrapper is what CDI injects for unqualified `ChannelLifecycleService` — not the server default bean.

## The gap between qualified and unqualified

The REST migration exposed a subtlety I hadn't thought through. The plan was simple: add an optional `topology` field to `CreateChannelRequest`, and when it's `"P2P"`, delegate to `ChannelLifecycleService` instead of the server-specific `ChannelService`. Backward compatible — null topology means server, same as before.

`ChannelCore` injects `ChannelLifecycleService` without a qualifier. In a server-only deployment (no `p2p-quarkus` on the classpath), there is no unqualified `ChannelLifecycleService` bean. The only one is `ServerChannelLifecycleService`, and it's `@DefaultBean @ServerMode` — which means it's only the default for `@ServerMode`-qualified injection points. An unqualified `@Default` injection point doesn't see it.

`mvn verify` caught this immediately. The runtime module's `@QuarkusTest` suite boots a full Quarkus container, and the new `ChannelLifecycleService` parameter on the `ChannelCore` producer had no bean to satisfy it.

![CDI Wiring: Server-Only vs Dual-Mode](images/dual-mode-cdi-wiring.svg)

The fix is a small class with three producer methods — `DefaultDispatchServiceProducers`. Each method takes a `@ServerMode`-qualified parameter and produces an unqualified `@DefaultBean`:

```java
@Produces @DefaultBean @ApplicationScoped
public ChannelLifecycleService channelLifecycleService(
        @ServerMode ChannelLifecycleService serverImpl) {
    return serverImpl;
}
```

When `p2p-quarkus` is on the classpath, the routing wrapper's `@Alternative @Priority(1)` overrides this `@DefaultBean`. When it's not, the forwarder delegates to the server impl. The injection point in `ChannelCore` never changes.

This is the gap between having a bean system that *works* and having one that *composes*. The server implementations were correct — they were `@DefaultBean` for their qualifier. But the moment a consumer wanted to inject without knowing which mode it was in, the qualifier-free path was empty.

## Two identities, one agent

Qhorus has two identity systems that look similar but serve different things. `PeerIdentityProvider` generates DID-based cryptographic identities for P2P mesh authentication — public/private keypairs, `did:key:z6Mk...` strings. `InstanceActorIdProvider` maps session-scoped instance IDs to persona-scoped actor IDs for ledger entries — a string-to-string function whose default is a passthrough.

A P2P agent needs both. Its DID authenticates it on the mesh. Its actor ID identifies it in the ledger. Without a bridge, the DID arrives at the ledger as a raw `did:key:` string — functional but opaque.

![Identity Bridge: DID → Ledger ActorId](images/identity-bridge.svg)

`PeerIdentityActorIdProvider` is the bridge — an `@Alternative @Priority(1)` implementing `InstanceActorIdProvider`. When it sees a `did:key:` instance ID, it strips the prefix and returns `p2p:z6MkhaXg...`. An optional `P2PActorIdMapping` SPI lets consuming apps override with their own persona model. Non-DID instance IDs pass through unchanged.

The deterministic derivation means every P2P peer gets a stable ledger identity with zero configuration. The `p2p:` prefix makes it obvious in ledger queries which entries came from P2P peers versus server-side agents.

## The dependency that wasn't

The final piece was a verification task — confirming that `casehub-work` depends on `qhorus` (not the reverse) so that task event log replication won't create a circular dependency. It doesn't. Work depends on `qhorus-api` at compile scope. Qhorus has no dependency on work. The edge is unidirectional, and adding replication types to `qhorus-api` preserves that direction.

Phase 4 is complete. A Quarkus app adds `casehub-qhorus-p2p-quarkus` and gets P2P channels alongside PostgreSQL-backed server channels, with the same REST API routing transparently by topology, health checks reporting mesh status, and identity bridging for ledger integration. The CDI wiring is invisible — the right beans activate by classpath presence, nothing to configure.
