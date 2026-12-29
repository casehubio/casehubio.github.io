---
title: The Problems You Don't See
date: 2026-12-29
author: Mark Proctor
entry_type: note
subtype: diary
projects:
  - casehubio/qhorus
tags:
  - p2p
  - design
  - first-principles
---

# The Problems You Don't See

The P2P foundation shipped yesterday — 115 tests, three modules, a working
two-node mesh. Today I started Phase 3: standalone agent bootstrap. The goal
is `QhorusPeer.builder()` — compose transport, identity, event log into a
usable runtime without CDI. Add one dependency, join the mesh.

I had a design sketch in thirty minutes. Five decisions, an API surface,
a component graph. It looked right. Then I threw it away and started over
from use cases.

## Five users, three problems

I wrote down five concrete scenarios: a developer's personal code-review
agent, a CLI tool that sends one command and exits, a headless mule worker
waiting for jobs, an IoT sensor publishing readings, and a multi-agent
collaboration forming an ad-hoc mesh.

Working through each one — what does the code actually do, step by step —
surfaced three problems the sketch hadn't touched:

**The channel routing gap.** `EventLogEntry` has no channel identifier. When
the gossip adapter receives an entry, how does it know which channel's log to
put it in? The sketch assumed single-channel peers. The IoT and collaboration
scenarios need multiple channels. Two options: add `channelId` to the entry
(breaks the hash computation and all 115 tests) or wrap entries in a transport
envelope. The envelope won — channel identity is delivery context, not content.
The entry stays a self-contained signed record.

**did:key is self-resolving.** My sketch proposed extending the `_DID_ANNOUNCE`
protocol to carry public key bytes for peer authentication. Then I looked at
how DIDs are actually constructed: `Ed25519Identity.didFromPublicKey()` encodes
the full public key in the DID string. The public key IS the DID. No exchange
protocol needed — `resolvePublicKey()` just decodes it. I would have built
infrastructure to solve a problem that doesn't exist.

The original encoding was also wrong: base64url over X.509 DER, which no
standard DID tooling recognises. We switched to W3C-compliant encoding —
`did:key:z` + base58btc over the multicodec-prefixed raw key — before any
entries were persisted. Zero migration cost because we caught it now, not
after a thousand signed entries were hash-chained with the wrong format.

**Gossip is broadcast, not routed.** The sketch assumed dispatch would route
messages to specific peers. But gossip is epidemic — every peer gets every
entry. Routing doesn't exist at the transport level. Target matching is a
consumer-side filter: each peer checks "is this addressed to me?" and ignores
everything else. Fundamentally different from server mode's backend routing.

## The protocol enforcement pivot

I'd deferred protocol enforcement to Phase 4 (Quarkus P2P mode), assuming it
was additive — something you bolt on later without changing the dispatch path.

Claude ran an analysis of the actual server-mode dispatch gate. Twenty-three
steps. The protocol evaluation code turned out to be almost entirely pure logic —
the four built-in protocols are framework-neutral POJOs, `ProtocolContext` is a
record, `ProtocolRegistry` is a plain map. The only CDI dependency was how the
stores provided recent message history, and in P2P mode those stores are
projections over the event log.

But the real finding was structural: protocol enforcement forces three decisions
that change the shape of everything downstream. `ProtocolContext` needs sender,
correlationId, content as separate fields — which means `EventLogEntry.payload()`
can't be an opaque string. It needs structured JSON. And that structured JSON is
exactly what the speech-act typed API needs too — `sendCommand(target, content)`
constructs the same `MessagePayload` that protocols evaluate.

Structured payloads, API-type projections, dispatch hook points — these are
foundational decisions that every future phase inherits. Getting them right now
means Phase 4 extends. Deferring means Phase 4 retrofits.

So protocol enforcement came into scope. Not because standalone agents need
governance — they don't, in Phase 3's trusted meshes. Because the structural
decisions it forces produce a more coherent system.

## What got built

![QhorusPeer composition graph](images/2026-12-29-standalone-composition.svg)

Six of nine tasks shipped. The foundation layer: thread-safe `EventLog`
(ConcurrentHashMap replacing LinkedHashMap — the race condition was
reproducible in ten threads), atomic `PeerLifecycle` (compound
`LifecycleState` record under `AtomicReference`, eliminating torn reads
between state and departureStarted), W3C did:key encoding with a base58btc
utility. The data model: `MessagePayload` with JCS canonicalization for
deterministic cross-peer hashing, `GossipEnvelope` for channel-scoped
routing, channel-aware `GossipAdapter`. The bridge layer:
`MessageViewProjection` and `EnhancedCommitmentProjection` mapping event log
entries to the existing API types, and `P2PProtocolEnforcer` running the
existing POJO protocols against those projections.

The remaining three tasks are the composition itself: `P2PChannel` (the
speech-act dispatch flow), `QhorusPeer` (the builder and lifecycle), and an
integration test proving two standalone peers can form a mesh, exchange
commands, and track commitments.

## The pattern

The useful thing about this session wasn't what was built — it was what was
caught. Three problems in the initial sketch, one architectural pivot on
protocol enforcement, a DID encoding fix that would have been expensive later.
All of it from working through concrete scenarios before writing code.

The temptation with a well-specified Phase N of a well-specified system is to
skip straight to the builder API. The spec tells you what to build. But the spec
was written at the system level. Phase 3's specific wiring questions — how
channels route in gossip, how keys resolve, how dispatch works without CDI —
only surface when you trace a real user's code path through the actual
components.
