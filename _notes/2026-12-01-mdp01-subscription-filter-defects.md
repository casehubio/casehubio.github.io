---
layout: post
title: "Three Ways a Subscription Filter Can Ruin Your Day"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [subscription-engine, expression, mvel, jq, alpha-network, error-isolation]
---

# Three Ways a Subscription Filter Can Ruin Your Day

The expression probe experiment for the NLP compositional layer compiled fifty single-clause conditions into real subscription filters and pushed 129 hand-built events through `SubscriptionEngine.publish`. MVEL passed 129 of 129 — but only because the test fixtures were shaped to avoid three behaviours that would have broken it in production. JQ scored zero through the engine, 129 of 129 outside it. The gap between "works in a unit test" and "works in the pipeline" turned out to be three distinct defects, each in a different layer.

## The JQ date wall

The JQ expression engine converts event properties to JSON via Jackson's `ObjectMapper.valueToTree()`. A plain `ObjectMapper` doesn't know how to serialize `java.time` types — `LocalDate`, `Instant`, `ZonedDateTime` all throw `IllegalArgumentException`. Every JQ filter over an event containing a date was DOA.

The fix is mechanical: register `JavaTimeModule` on both `JQExpressionEngine` and `JQEvaluatorCore` mappers, and add `jackson-datatype-jsr310` as a dependency to `expression-core`. Worth noting that Jackson serializes `Instant` as an epoch numeric by default, not an ISO string, so filter authors writing `.timestamp > "2026-01-01T00:00:00Z"` will silently get `false` — a numeric-vs-string comparison that JQ doesn't flag as an error.

## The poison filter

This one is architectural. The subscription engine registers each subscription as a filter predicate in the alpha network's `FilterNode`. When `FilterNode.add()` calls `filter.test(object)`, the predicate is evaluated — and if it throws, the exception propagates up through `TypeNode`, out of `AlphaDataSource.add()`, and kills `publish()`. Every other subscription on that event — different filter, different user, different tenant — silently doesn't fire.

![Filter isolation before and after](images/2026-12-01-filter-isolation.svg)

The alpha network already had error isolation for subscriber delivery — `FanOutProcessor` wraps each `DataProcessor.add()` in try/catch. But it didn't have isolation for filter *evaluation*. The predicate was trusted. The fix wraps `filter.test()` in `FilterNode.add()` with the same pattern: catch, log, treat as non-matching. A broken filter poisons only its own subscription, not the entire event pipeline.

## The MVEL cache bomb

MVEL3's transpiler writes compiled lambdas to a persistent file cache under `target/generated-classes/mvel`. The intent is performance — reuse compiled artefacts across JVM restarts. The problem: a failed block compile followed by a successful one in the same process corrupts the cache. Every subsequent MVEL compile in every later process then fails until someone manually deletes the directory.

In a subscription engine where filters are compiled lazily on first evaluation, this means one bad filter expression — entered by a user, deserialized from a store, arriving from an API — can cascade into a permanent failure across the entire platform. The compile failure itself is caught and reported, but the corruption it leaves behind is invisible until the next compile attempt.

MVEL3 controls this via a system property: `mvel3.compiler.lambda.persistence`. It defaults to `true`. Setting it to `false` disables file-based caching entirely. The in-memory cache in `MvelExpressionEngine` already handles cross-call reuse within a process, so the persistent cache buys nothing that isn't already covered. We disable it in a static initializer.

## The pattern

Three different layers (Jackson serialization, alpha network dispatch, MVEL compilation), three different failure modes (crash, silent swallow, persistent corruption), one shared root cause: the subscription engine was the first consumer to push real-world data shapes through the expression pipeline. Unit tests shaped their inputs to what worked. The expression probe didn't.
