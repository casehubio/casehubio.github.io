---
layout: post
title: "Teaching the Corpus to Talk Back"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, variation-corpus, management-api, usage-stats]
---

# Teaching the Corpus to Talk Back

The variation corpus has been a black box. Variations go in — through confirmation, LLM generation, cross-namespace transfer — and the matching engine uses them. But there's been no way to ask the corpus what it knows, how it got there, or whether any of it is actually working.

We built the management surface and usage tracking to fix that.

## Provenance — where every variation came from

Every variation now carries metadata: who created it, when, and how it got there. A `VariationSource` enum — MANUAL, CONFIRMED, GENERATED, TRANSFERRED, IMPORTED — tags each entry at registration time. The `VariationDetail` record carries the source, a timestamp, and an origin identifier (the confirming principal's ID for confirmed variations, the source namespace for transferred ones).

The interesting design constraint: this metadata lives on the management path, not the resolution path. `VariationCorpus.lookup()` still returns a bare `Optional<String>` — no metadata, no allocation, no overhead. The `VariationDetail` record appears only when operators query through the management API. Two representations of the same data, separated by the boundary between "resolve as fast as possible" and "tell me what's going on."

## The approval SPI

Not every variation should go straight into the active corpus. LLM-generated variations might be wrong. Cross-namespace transfers might be inappropriate. We needed a gate — but building an approval queue into platform would reinvent what casehub-work already provides.

The solution: a `PendingVariationHandler` SPI in platform-api with a `@DefaultBean` no-op that auto-approves everything. When a namespace has `approvalRequired = true` on its config, the confirmation feedback loop and cross-namespace transfer observer route through the handler instead of registering directly. The no-op handler calls `corpus.register()` immediately — current behaviour preserved. When casehub-work's adapter module displaces the default, variations land in a work queue instead.

The key decision was keeping the handler one-directional. Platform submits pending variations. The downstream module handles the queue, the operator UX, and calls back through the management API when approved. Platform doesn't need to know how approval works — only that something downstream will handle it.

![Variation corpus management and usage layers](images/variation-corpus-management-layers.svg)

## Usage tracking on the hot path

Hit counts need to live where matches happen — inside `InMemoryManagedVariationCorpus.lookup()`. One `AtomicLong.incrementAndGet()` per match, same lock-free pattern as `IntentMetrics`. The counter and last-hit timestamp feed back through `variationDetailsOf()` when the management API asks for them.

Miss tracking is different. The corpus doesn't know what the caller was looking for when nothing matched — it just sees a lookup that returned empty. So misses live in `IntentMetrics`, recorded by `TemplateBackedIntentNormaliser` when both the template engine and the corpus template fallback return nothing. Coverage score falls out of the existing counters: mechanical resolves divided by total queries.

Dead variation detection is computed on demand: scan all variations, filter by zero hits and created-before-threshold. No background sweep, no scheduler, no extra state. The `deadVariations()` API accepts a configurable threshold (default 30 days) so operators control what "dead" means.

## What this opens up

The management API and usage stats are the foundation for the corpus health dashboard. Operators can now browse variations with provenance, search across namespaces, manage templates, bulk-import from files, and identify dead weight. The approval SPI means downstream modules can gate variation registration without platform knowing the mechanics.

The hit tracking raises an interesting question for later: should dead variations be automatically pruned, or just reported? For now, the report is enough — operators decide. But the data is there when the answer changes.
