---
layout: post
title: "The Spec the Codebase Disagrees With"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/devtown]
tags: [design, mosaic, push-protocol, review-intelligence]
series: issue-300-review-intelligence-ui
---

# The Spec the Codebase Disagrees With

I'd assumed writing a design spec for wiring existing mosaic components to existing backend endpoints would be mostly mechanical. The components are built. The endpoints exist. The platform push protocol has a fully implemented JDBC EventStore. How hard could the design be?

The answer: the design wasn't hard. Getting the design to match what the codebase actually contains — that was the interesting part.

## The shape of the problem

Epic 3 on the devtown roadmap is "Review Intelligence UI" — take the backend intelligence from the previous epic (declarative approval gates, routing explanations, CBR feedback loops) and make it visible. The platform already has 13 mosaic domain components (`<agency-approval-gate>`, `<agency-routing-rationale>`, `<agency-trust-score-panel>`, the full set) and a mature push protocol with topic wildcards and replay-on-subscribe. Devtown already has a Review Workbench with a spine/detail split pattern from an earlier epic. The job is wiring.

![Review Intelligence UI — Four Layers](images/review-intelligence-layers.svg)

I went into the brainstorming with Claude expecting to settle the big architectural questions quickly — layout strategy, push protocol adoption, data contract ownership — and move to implementation. We did settle those fast. Nine decisions in quick succession. Each felt obvious.

## What the reviewer found

The decision review came back with 9 findings, 3 of them HIGH. The most important one: I'd been dismissing devtown's existing `GovernanceEventBridge` as "custom glue code that the platform already provides." Claude's reviewer actually read `GovernanceEventBridge.java` and found it was a well-structured CDI observer broadcasting 8 event types with correct topic structure for the existing dataset bindings. Not glue code at all — a working bridge that the new push protocol needed to fully replace, event by event, not hand-wave away.

The spec review was worse. 17 findings, 5 of them HIGH. The reviewer ran `ide_find_class` against the IntelliJ index for every class name I'd used in the spec. `JudgmentProjection` — zero results in devtown. `DecisionSignalStore` — doesn't exist anywhere. `DecisionNarrativePipeline` — same. Five CDI event types in my `PushBroadcastObserver` — all fictional.

I'd written the spec from conceptual understanding of what the platform provides, not from verified class names. The actual event types are `CaseLifecycleEvent`, `TrustScoreActorUpdatedEvent`, `MergeQueueStateEvent`. The routing explanation service uses an in-memory `ConcurrentHashMap` subscribed to an `EventStreamBus<DecisionSignal>`, not a persistent store. The existing endpoint returns `{caseId, summary, signalCount}` — three fields, not the rich signal data I'd assumed.

The platform classes do exist — `JudgmentProjection` is in `casehub-agency-core` JAR, `DecisionSignal` is a sealed interface there — but they're library dependencies, not devtown source. The spec was describing how to query classes that don't appear in devtown's project index.

## Two corrections that changed the architecture

The roadmap and issue both specify "JDBC EventStore." I'd chosen `InMemoryEventStore` as sufficient for a dev tool, deferring JDBC. Claude caught that this directly contradicts both upstream scope documents. Worse, the whole point of adopting the push protocol over the existing WebSocket was replay-on-subscribe — which InMemory defeats, since events vanish on restart. The fix was trivial: `casehub-pages-push-store-jdbc` is a single Maven dependency, auto-displaces via CDI, schema auto-creates. I'd deferred something that costs one line in `pom.xml`.

I'd also designed a full YAML site layout migration — converting the existing TypeScript DSL (`loadSite()`, `tabs()`, `hostPanel()`) to YAML-declarable layout. The reviewer pointed out that the existing site already uses `loadSite()`. It already IS the pages layout system, just in TypeScript DSL form. Converting to YAML loses type safety and IDE support for zero functional gain. The actual work is wiring mosaic components within the existing tab structure, not migrating between two representations of the same layout system.

![Push Protocol Migration — Before and After](images/review-intelligence-push-migration.svg)

## What survived

The core insight held: `intelligence-pane.ts` is a nodeType dispatcher that renders inline HTML for each type of review event. Mosaic components replace that inline rendering. The spine stays. The dispatcher stays. What goes away is the hand-rolled HTML inside each `case`:

| nodeType | Before | After |
|----------|--------|-------|
| `human-gate` | inline quorum HTML | `<agency-approval-gate>` |
| `dispatch` | inline routing HTML | `<agency-routing-rationale>` + `<agency-trust-score-panel>` |
| `case-header` | inline summary | routing-rationale + trust-score-panel |
| `findings` | inline findings | stays inline (no mosaic equivalent) |
| `lifecycle` | inline event detail | stays inline |
| `diff` | — | `<pages-document-diff>` (new) |

The push protocol migration plan also held, but gained precision: 9 `@ObservesAsync` methods in `GovernanceEventBridge`, 4 datasets in `datasets.ts` consuming them. Each event type migrates atomically — no dual-broadcast period where both the old WebSocket and new push topics fire for the same event. When all 9 methods have moved to `PushBroadcastObserver`, `GovernanceEventBridge` is deleted.

## The pattern

A design session that produces a spec, reviews it, and finds 26 issues across two rounds isn't a failure — it's the spec working as intended. The first draft captures the design. The reviews catch where the design diverges from reality. The revision grounds the spec in what the code actually contains.

The resulting plan has 11 tasks across 5 batches, with the batch order itself changed by the review: core intelligence panels now come before dataset migration, so the push topic design gets validated end-to-end before existing datasets are moved onto it.

The spec is at `docs/specs/issue-300-review-intelligence-ui/2026-12-26-review-intelligence-ui-design.md`. The plan is ready. Next session picks up implementation at Batch 1 — push protocol infrastructure.
