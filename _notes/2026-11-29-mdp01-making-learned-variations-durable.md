---
layout: post
title: "Making Learned Variations Durable"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [template-matching, persistence, adaptive-tier, spi]
---

# Making Learned Variations Durable

The adaptive template matching tier has an elegance problem. When an LLM classifies a novel phrasing with high confidence, `AdaptiveTemplateRegistry` atomically adds the new pattern to the in-memory snapshot — the system gets smarter over time. The paraphrase cliff recedes. And then the JVM restarts, and every learned variation vanishes.

For qhorus governance channels, where agents interact over days and weeks, this means every deploy regresses the matching quality. The adaptive tier's value is in what it learns. Without persistence, that learning is ephemeral.

## Two stores, not one

We needed to persist two distinct data types: **learned variations** (permanent knowledge — regex pattern strings that survive indefinitely) and **classification cache entries** (ephemeral — LLM classification results with TTL). These have fundamentally different lifecycles, so we gave them separate SPIs rather than forcing both through one interface.

`VariationStore` is the simpler of the two. Four methods: `save`, `loadAll`, `delete`, `deleteAll`. The interesting record is `LearnedVariation` — it captures the namespace, template name, and the pattern string itself. This is the same string that goes into `TemplateDefinition.patterns()`, so reload doesn't require re-running any NLP pipeline.

`ClassificationCacheStore` is more involved because the existing `ClassificationCache` has four distinct entry types: positive and negative classifications (from the LLM fallback), plus positive and negative embedding results (from the cosine similarity rescue path). We modelled these as a sealed `CachedEntry` hierarchy — the JPA implementation stores them in a single table with a discriminator column.

![Variation Store Architecture](images/variation-store-architecture.svg)

## Async writes, synchronous loads

The critical design choice: writes are fire-and-forget async, loads are synchronous.

Matching is on the hot path. A synchronous JPA write after every high-confidence classification would add transaction latency to every LLM fallback. Instead, after the in-memory snapshot is updated via CAS, we fire the store write on a separate thread. If the JVM crashes between the in-memory update and the store write, we lose at most one variation — the LLM will re-learn it on the next encounter.

Loading is different. When `register()` is called for a namespace, we synchronously load all persisted variations and merge them into the snapshot using the same `registerLearnedVariation()` code path. Collision detection and variable preservation checks still run on reload — we don't blindly trust what's in the database.

For the classification cache, loading is lazy. The first `get()` call for a namespace triggers a one-time `loadAll()`, populating the in-memory maps with entries whose TTL hasn't expired. A `ConcurrentHashMap.newKeySet()` tracks which namespaces have been loaded — `add()` returns `true` on first access, thread-safe without additional synchronisation.

## Keeping it framework-neutral

The template-registry modules have no CDI dependency — they're pure Java with constructor injection. We kept it that way. `AdaptiveTemplateRegistry` gains a `VariationStore` and `ExecutorService` parameter; `ClassificationCache` gains a `ClassificationCacheStore` and `ExecutorService`. Existing constructors default to `VariationStore.noOp()` and `ClassificationCacheStore.noOp()` — no-op singletons that silently discard writes and return empty on load. Callers wire whatever implementation they want.

The JPA module (`template-registry-jpa`) follows the `-jpa-common` pattern from the platform: `jakarta.persistence-api` as `provided`, `hibernate-core` test-only, framework-neutral POJO stores that work in both Quarkus and Spring. Flyway migrations at `V8000`/`V8001`. H2 for tests.

## What this opens up

Persistence means the adaptive tier compounds knowledge across deploys. A governance channel that's been running for a month will match paraphrases instantly that it had to send to the LLM on day one. The classification cache persistence is less dramatic but still valuable — it avoids re-spending tokens on inputs the LLM already classified, as long as the TTL hasn't expired.

The opt-in flag (`casehub.template.variation-store.enabled`, default false) means existing deployments are unaffected. Turn it on, add the JPA module to the classpath, and the adaptive tier starts remembering.
