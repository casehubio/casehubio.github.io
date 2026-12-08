---
layout: post
title: "One Call, Three Dimensions: Bridging Eidos to A2A v1.0"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [a2a, interop, agent-identity, bridge, standards]
---

# One Call, Three Dimensions: Bridging Eidos to A2A v1.0

A2A v1.0 became a Linux Foundation standard in March 2026. 150+ member organisations, production deployments on all three clouds. If you want your agents to be discoverable, A2A is the network to be on.

Eidos has the richest structured agent identity model I've seen — disposition profiles with weighted Jungian cognitive functions, vocabulary-grounded capability hierarchies with subsumption matching, archetype derivation, per-capability routing signals. The problem: none of that maps cleanly to A2A's flatter schema.

## The Core Tension

A2A Agent Cards describe agents with eight required fields: `name`, `description`, `version`, `supportedInterfaces`, `capabilities` (protocol feature flags), `defaultInputModes`, `defaultOutputModes`, and `skills`. That's it. Skills have an id, a name, a description, and tags. No routing signals, no disposition, no cognitive profiles.

I spent time debating whether to make eidos conform — replace our internal `A2A_CARD` render format with the spec-compliant one. The answer came when I asked the right question: what do we lose?

The internal format powers identity-aware dispatch inside CaseHub. The engine uses disposition axes, cognitive profiles, and per-capability routing signals (`qualityHint`, `latencyHintP50Ms`, `epistemicDomains`) to make nuanced selection decisions. Flatten that into A2A's skill/tag model and you lose the precision that makes eidos interesting. The internal `A2A_CARD` name was aspirational — it was never an A2A card, just CaseHub's own machine-readable identity format.

The bridge is an external exchange adapter. CaseHub agents present a spec-compliant vCard to the outside world while keeping the full HR record for internal use.

![A2A Bridge Architecture](images/a2a-bridge-architecture.svg)

## How the Bridge Works

`A2ACardEmitter.emit(descriptor, serverConfig)` takes an `AgentDescriptor` and an `A2AServerConfig` (runtime deployment data — endpoints, protocol bindings) and returns a signed `A2AAgentCard`.

Three dimensions of mapping happen inside:

**Identity → standard fields.** Agent name, version, and provider map directly. The description is synthesized via a priority chain: if the agent has a briefing under 200 characters, use it verbatim. If a ChatModel is available, generate a natural-language description. Otherwise, compose structurally from slot + capabilities + archetype.

**Capabilities → skills.** Each `AgentCapability` becomes an A2A `AgentSkill`. Tags are derived from vocabulary ancestry — walk `specializes()` up to depth 3 and add each ancestor's value. If the capability has `epistemicDomains`, those domain keys become tags too. `inputTypes`/`outputTypes` get mapped from eidos semantic labels to MIME types (`"code"` → `"text/plain"`, `"json"` → `"application/json"`, unknowns → `application/x-eidos-{label}`).

**Everything else → extensions.** Disposition profiles, archetype metadata, cognitive function weights, vocabulary framework index, goals, constraints, and per-capability routing signals go into a `casehub-eidos` extension block with a `schemaVersion` field. Standard A2A consumers ignore it. CaseHub-aware consumers read the extension for the rich identity data.

## Signing

The bridge uses `DocumentSigningService.signDetached()` from `casehub-platform-api` — not ledger's attestation signing. Card signing is document signing: authenticate the card's contents. Attestation signing is about evidencing agent behaviour. Different concern, different SPI. Ships with `NoOpDocumentSigningService` by default; production signing plugs in at deployment time.

JCS canonicalization (RFC 8785) is stubbed — full canonicalization is needed before production signing produces reproducible signatures. That's a deployment concern, not a bridge concern.

## What the Review Caught

The code reviewer flagged `A2ACapabilities.extensions` using raw `Map<String, Object>` instead of a typed record. Fair point — added `A2AExtension(name, data)` to restore compile-time type safety. Also caught silent exception swallowing in the signing path; signing failures now log instead of silently returning unsigned cards.

The CDI wiring question (no `@ApplicationScoped` on the emitter) is real but intentional for now. The class lives in `eidos-core`, which is CDI-agnostic. CDI annotations will come when the runtime module wires the emitter as a managed bean.

## What This Opens Up

Any agent described in eidos is now one method call away from being discoverable by any A2A-compatible system. The extension block means CaseHub-aware agents on external networks can read the full identity — disposition, archetype, cognitive profile — without proprietary integration.

Card hosting (`.well-known/agent.json`) and multi-tenancy URL mapping are out of scope for this issue. The bridge produces the card; serving it is a deployment concern.
