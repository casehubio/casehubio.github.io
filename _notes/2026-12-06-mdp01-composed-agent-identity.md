---
layout: post
title: "Composed Agent Identity"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [spi, identity, composition, overlay]
---

# Composed Agent Identity

Eidos has always had a split between authored identity and lived state. You register an `AgentDescriptor` with the authored baseline — slot, disposition, capabilities, goals — and that's what `AgentRegistry.findById()` returns. But neocortex owns the lived personality: cognitive function activations shift disposition weights over time as the agent interacts with real work. The authored descriptor becomes a snapshot of who the agent was declared to be, not who it has become.

The workaround was `findEffective()` on `AgentRegistry`, backed by `LivedDispositionSource`. It composed evolved disposition onto the authored baseline. The problem was structural: the composition logic was duplicated across both registry implementations (JPA and in-memory), it only handled disposition, and it was baked into the registry interface where nobody called it. Zero callers outside tests — consumers either didn't know it existed or went straight to neocortex internals.

## The composition SPI

The fix is a standalone resolver with a general-purpose overlay mechanism.

![Before and after: findEffective on AgentRegistry vs EffectiveAgentResolver with overlay chain](images/effective-agent-resolver-before-after.svg)

`AgentIdentityOverlay` is the extension point — descriptor in, descriptor out, with a priority that determines chain order. Pipeline semantics: each overlay receives the previous overlay's output, not the original authored descriptor. The contract is deliberate about identity: return the same object reference if you made no changes (enables cheap equality checks), and never touch `agentId` or `tenancyId` (the resolver asserts invariance post-chain and throws if either mutates).

```java
public interface AgentIdentityOverlay {
    AgentDescriptor apply(AgentDescriptor authored);
    default int priority() { return 0; }
}
```

`EffectiveAgentResolver` is a concrete `@ApplicationScoped` class, not an SPI. The overlays are the extension point; the resolver's logic is deterministic — fetch, chain, assert. This follows the `CdiPromptAssembler` precedent: a concrete class that discovers and chains SPI participants.

## Why LivedDispositionSource survived

I nearly deleted `LivedDispositionSource` as part of this. The new overlay SPI subsumes it — anything disposition can do, the broader overlay can do. But the deep analysis changed my mind.

`LivedDispositionSource` is a typed facade. Its implementor works with `AgentDisposition`, not the full descriptor. It doesn't need to know about `toBuilder()`. The identity optimization (`==` check on the disposition object) is built into the adapter, not pushed onto every implementor. The interface says "I only touch disposition" at the type level — a constraint that `AgentIdentityOverlay` can't express.

`DispositionOverlayAdapter` bridges the two: it discovers any `LivedDispositionSource` bean, wraps it as an `AgentIdentityOverlay` at priority 1000, and handles all the descriptor rebuild plumbing. Neocortex's existing implementation requires zero code changes — the interface is unchanged. The adapter just picks it up.

The pattern generalises. If a future overlay concern is narrow enough to warrant its own typed facade — say, a `GoalStateOverlay` that only modifies goal lifecycle state — the same adapter pattern applies. The resolver sees one chain of `AgentIdentityOverlay` instances; the implementor works at whatever abstraction level fits their concern.

## What goes away

`findEffective()` is removed from `AgentRegistry` entirely — both the default method and both runtime overrides. `NoOpLivedDispositionSource` and its `@DefaultBean` producer are gone. The 180 lines of duplicated composition logic across JPA and in-memory registries are replaced by one 80-line resolver and one 35-line adapter.

The cross-repo picture: neocortex#1304 tracks the participant side (neocortex registers its `LivedDispositionSource` — no changes needed), and agency consumers will migrate from `agentRegistry.findById()` plus manual workarounds to `effectiveAgentResolver.resolve()`.

## The identity assertion

The decision review surfaced this one. The overlay SPI gives implementors full access to `toBuilder()` — they could accidentally change `agentId` or `tenancyId`. Every other layer in the platform enforces tenancy isolation structurally (unconditional `WHERE tenancy_id = :tenancyId` in every query, non-null `tenancyId` in every compact constructor). The overlay chain would be the one place where a buggy implementation could silently produce a cross-tenant descriptor.

The fix is a post-chain assertion: compare `agentId` and `tenancyId` before and after. Two string comparisons, O(1), throws `IllegalStateException` if either changed. Structural enforcement catches bugs that trust does not — even when the trust is justified.
