---
layout: post
title: "Colons, Not Dots"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/devtown]
tags: [push-protocol, mosaic, implementation, review-intelligence]
series: issue-300-review-intelligence-ui
---

# Colons, Not Dots

Continues from [The Spec the Codebase Disagrees With](2026-12-26-mdp01-the-spec-the-codebase-disagrees-with.md).

The spec said push topics would be `reviews.{caseId}.status` and `governance.queue`. Reasonable names. The kind of thing you write in a design doc when you haven't read the library source yet.

The TopicRegistry in `casehub-pages-push` uses a trie internally, and its separator is `:`, not `.`. Dots are valid characters within a segment — they don't split. So `reviews.abc123.status` is one opaque topic name, not three segments. Wildcard matching like `reviews:*:status` only works with the colon separator. The spec's topic names were silently wrong.

This is the kind of thing a spec can never catch. The design decision itself — resource-oriented push topics for live updates — was correct. The separator is an implementation detail that only exists in the library source, not in any consumer guide.

![Push protocol wiring](images/push-protocol-wiring.svg)

## The H2 problem

The spec called for `casehub-pages-push-store-jdbc` to persist push events. The JdbcEventStore's `append()` method uses `ON CONFLICT (topic) DO UPDATE SET next_seq = push_topic_seq.next_seq + 1 RETURNING next_seq` — PostgreSQL syntax that H2 doesn't support, even in PostgreSQL compatibility mode. The `initSchema()` uses `now()` as a default timestamp, also PostgreSQL-specific.

Devtown runs on H2 in both development and production. The JDBC store was designed for the pages application, which runs on PostgreSQL. Rather than writing an H2-compatible event store or switching devtown's datasource, I dropped the JDBC dependency and used `InMemoryEventStore` from the push-runtime module. Push events don't need durability for a development-tier application — the events are transient triggers for UI updates, not audit records. When devtown moves to PostgreSQL, adding `push-store-jdbc` to the classpath activates the JDBC store automatically via CDI displacement. No code changes needed.

## The monolith that shrank

The intelligence pane was 303 lines of inline rendering — five nodeType views (`case-header`, `dispatch`, `findings`, `human-gate`, `lifecycle`) all in one Lit component, each with its own fetch logic, its own HTML templates, and its own CSS. We replaced three of them with mosaic component tags:

- `human-gate` became `<agency-approval-gate>` — one line
- `dispatch` became `<agency-routing-rationale>` plus `<agency-trust-score-panel>` — a few lines
- `case-header` got the same pair, keeping only the PR metadata header inline

The findings and lifecycle views stayed inline — findings has no mosaic equivalent, and lifecycle is a three-line event display that doesn't need a component.

The result was a net reduction of 40 lines. More importantly, the pane's data fetching simplified. The old code had a 50-line `_loadData()` switch statement fetching from 5 different endpoints with manual promise composition. The mosaic components handle their own data — `trust-score-panel` takes an `endpoint` and `actor-id` and fetches internally. The pane just needs routing explanation data for the two nodeTypes that use `<agency-routing-rationale>`.

## Bridging two WebSocket worlds

The dataset migration was the most interesting engineering problem. Devtown's 15 REST data sources use `restSource` from the pages library, and four of them have WebSocket triggers — when a matching event arrives over a WebSocket connection, the dataset re-fetches its REST endpoint. The trigger mechanism is simple: open a WebSocket, receive JSON messages, check the `topic` field against a filter.

The old `GovernanceEventBridge` broadcasts to all connected WebSocket sessions. The push protocol requires clients to send `listen` messages before receiving anything. The existing `WsTriggerPool` doesn't send subscribe messages — it just opens and listens.

I wrote a `PushTriggerPool` that wraps the push protocol's subscription handshake. It connects to `/ws/push`, sends a `listen` message with the topic patterns the datasets need (`governance:queue`, `reviews:*:status`), and routes incoming events to the same trigger handler interface the existing pool uses. The push event wire format — `{"op":"event","topic":"...","payload":{...}}` — happens to be identical to `GovernanceEventBridge`'s format, so the trigger filters just needed updated topic names.

GovernanceEventBridge stays as a parallel path. It still broadcasts to its own WebSocket, and both it and `PushBroadcastObserver` observe the same CDI events. Once every consumer has migrated, it can be deleted. But it's harmless running in parallel — the CDI event delivery is fire-and-forget.

## What's left

Batch 5: code diff. A `diff` nodeType for the spine that shows file-level diffs via `<pages-document-diff>`, backed by an endpoint that calls the existing `GitHubPrDiffClient`. That's the GitHub API integration — a different shape of work from the push protocol and mosaic wiring that dominated this session.
