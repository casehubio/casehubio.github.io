---
layout: post
title: "Making the Corpus Observable"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, variation-corpus, metrics, observability, domain-reports]
---

# Making the Corpus Observable

The learning loop registers variations. The seeder pre-generates them. The admission store gates what enters the corpus. But until now, nobody could answer: which variations actually get used? Which are dead weight? Is the corpus growing coverage or just growing?

Two changes close that gap: per-variation hit tracking with namespace-level resolution metrics, and a health dashboard that surfaces growth, staleness, and coverage trends through domain reports.

## The Corpus Becomes a Resolver

The variation corpus was a lookup table — surface forms mapped to canonical intents, populated by the learning loop and variation seeder. It stored phrases but sat off the resolution hot path. `TemplateBackedIntentNormaliser.resolve()` went straight to the structural template matcher.

That changed. The corpus is now a fast-path exact-match layer. `resolve()` tries `corpus.lookup(text)` first. A hit skips structural matching entirely — confidence 1.0, zero ambiguity, no politeness adjustment needed. A miss falls through to the template engine as before.

This matters because per-variation hit stats only make sense if the corpus is on the resolution path. Without it, the stats would track something nobody queries.

![Resolution path with four outcomes](images/resolution-outcomes.svg)

## Four Outcomes, Not Two

The old `IntentMetrics` had two counters: `mechanicalResolves` and `llmFallthroughs`. Neither was wired to production code — both sat at zero. Replacing them exposed a gap: `resolveMatched()` can return `Ambiguous` (two candidates within the ambiguity margin), which is neither a successful resolve nor a miss.

The new model has four mutually exclusive outcomes per query:

- **corpusHit** — exact match in the corpus, resolved at confidence 1.0
- **structuralHit** — corpus missed, template engine resolved with a single winner
- **ambiguous** — template engine found competing candidates, deferred to the caller
- **unresolved** — nothing matched at all

Three derived metrics fall out of these counters: `missRate` (what fraction goes completely unresolved), `ambiguousRate` (what fraction has competing candidates), and `corpusCoverage` (of things that resolved definitively, what fraction came from the corpus rather than the structural matcher). That last one is the learning-loop effectiveness signal — it should trend toward 1.0 as the corpus learns more phrases.

## Per-Entry Hit Tracking

Each surface form in `InMemoryManagedVariationCorpus` now carries a `HitRecord`: hit count, last-hit timestamp, and registered-at timestamp. `lookup()` increments the counter atomically on hit. A maintained `totalHits` counter avoids O(n) aggregation when the management API asks for corpus-level stats.

The registered-at timestamp enables stale variation detection. `staleVariations(corpus, thresholdDays)` returns entries that haven't been hit within the threshold — covering both "never hit since registration" and "used historically but abandoned." The threshold is a query parameter, not config — the caller decides what "stale" means for their context.

All of this is volatile. Counters reset on restart. The design is consistent with how `IntentMetrics` works — when persistent corpus storage lands, the stats become durable as extra columns on the same table.

## The Health Dashboard

A new `CorpusHealthReportProvider` surfaces corpus health through the same MCP domain-report mechanism that `IntentNormaliserReportProvider` uses for resolution metrics. The report has three sections:

**Corpora** — per-corpus entry health. Size, canonical count, total hits, source distribution (how many MANUAL vs CONFIRMED vs GENERATED entries), gap detection (canonicals with fewer than three variations), and stale count.

**Resolution** — per-namespace resolution metrics directly from `IntentMetrics`, plus promotion velocity derived from the snapshot history.

**Snapshots** — an hourly ring buffer capturing corpus state: total variations, canonical count, stale count, and per-namespace coverage and promotion counts. 168 entries — a week of hourly data. Enough to show growth trends and coverage improvement within a process run.

The source distribution required threading a `String source` field through the registration path. `VariationHitStats` gained a `source` field. `ManagedVariationCorpus` gained a `register(canonical, variations, source)` overload. The source is a string, not the `VariationSource` enum — platform-api can't depend on rule-language-api. Callers pass `"CONFIRMED"`, `"MANUAL"`, `"GENERATED"` as strings matching the enum names.

## What This Opens Up

The corpus is no longer a black box. An operator can see: coverage is at 78% and climbing. Three intents have only one variation each. Twelve variations haven't been hit in 30 days. Promotion velocity is 2.5 per hour — the learning loop is actively growing the corpus.

When persistent storage arrives, the snapshots become durable — trend analysis across restarts. For now, the volatile ring buffer is enough to tell whether the corpus is healthy within a running system.
