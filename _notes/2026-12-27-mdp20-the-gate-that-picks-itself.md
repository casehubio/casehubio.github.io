---
layout: post
title: "The Gate That Picks Itself"
date: 2026-12-27
entry_type: note
subtype: diary
projects: [casehubio/fsitrading]
tags: [risk-classification, normative-resolution, quorum, mifid-ii, platform-adoption]
---

# The Gate That Picks Itself

A trading risk classifier with one gate is straightforward. A trading risk classifier with four — global, desk, strategy, instrument — each with different approval requirements, candidate groups, and expiry deadlines, all potentially firing for the same trade? That's a conflict resolution problem.

The usual approach is to build a priority chain. Global sets the floor, instrument overrides it, and you hardcode the precedence. It works until someone adds a desk-level policy that's stricter than the instrument policy, and the override silently swallows it. Now you're debugging why a $5M equities trade sailed through with single approval when the desk policy required quorum.

The normative conflict resolution types in `casehub-agency` solve this differently. Each policy wraps its answer in a `NormDecision` — the decision itself, its source, and its specificity level. When multiple policies fire, `MostRestrictiveResolution` doesn't consult priority at all. It compares the gates directly: quorum beats no quorum, more reviewers beats fewer, shorter expiry beats longer. The most demanding gate wins, regardless of which scope produced it.

![Risk resolution flow](images/risk-resolution-flow.svg)

## What the classifier actually looks like

`FsiActionRiskClassifier` handles the action-type logic — full liquidations and counterparty closes always require dual approval, new positions are always autonomous. It also checks notional value against $1M and volatility against 2σ for the single-approver tier. The YAML registry handles everything scope-specific: the equities desk can set a 15% portfolio ratio threshold, AAPL can require desk head approval above $500K notional, momentum strategies can gate on high volatility.

The composite classifier collects decisions from both sources, wraps each in `NormDecision<RiskDecision>`, and resolves. If only one non-autonomous decision fires, it's returned directly — no resolution needed. If multiple fire, the most restrictive wins. The design decision to use exclusive resolution (one winning gate, not additive) is deliberate: MiFID II requires that high-risk trades are gated by appropriate authorization, not that every policy layer independently approves.

The QuorumConfig was the simpler call. The issue referenced `JudgmentProjection` — a channel protocol where reviewers post approval messages and a projection folds them into a consensus. That's designed for agent-to-agent deliberation on Qhorus channels. Human risk officers work through the WorkItem inbox, not Qhorus. `QuorumConfig.unanimous(2)` on the existing `GateRequired` path creates multi-instance work items through the mechanism already in place. The dual-gate scenario — risk officer and portfolio manager must both approve — works within the existing engine, with one caveat: the pool assignment strategy means both reviewers come from the combined candidate pool, not one from each group. An engine issue is filed for per-group partitioning.

## The audit trail that earns its keep

Each individual approval in a quorum gate produces a `GateApprovalLedgerEntry` — the approver's identity, timestamp, and decision, all feeding the Merkle chain via `domainContentBytes()`. When the quorum threshold is met, a `QuorumReachedLedgerEntry` records the aggregate outcome. Two approvals, two ledger records, one quorum record. That's the MiFID II Art.17 individual attribution chain — not "the trade was approved" but "this person approved at this time, and then this person approved at this time, and the quorum was reached."

The observer depends on `ActionGateApprovedEvent` from `io.casehub.engine.common.internal.event` — not public API. I filed an engine issue requesting either promotion to the public SPI or enrichment of the EventLog metadata with per-approver detail. The quorum observer is blocked by a separate issue: there's no dedicated event distinguishing individual approval from group-level quorum completion. Both are tracked and queued.

## What the YAML policies give a trader

A desk head can restrict equities trades above 15% portfolio ratio without touching Java code. An instrument-specific policy can gate AAPL above $500K notional to a specific approval group. A strategy-level policy can require review for momentum trades during high volatility. All of these compose with the Java classifier's action-type rules through normative resolution — no precedence bugs, no silent overrides.

The policies load from classpath at startup, which is intentional for Phase 1. Risk policies are compliance artifacts — they should go through change control, not hot reload. A follow-up issue tracks live reload for trading environments where startup latency matters.

The resolution strategy is what makes this work without custom conflict code. `MostRestrictiveResolution` is a 65-line record in `casehub-agency-core` that compares quorum, candidate set size, and expiry. The fsitrading composite classifier is 60 lines. The entire layered risk policy system — four scopes, three tiers, normative resolution — is under 400 lines of production code, because the hard part was already solved as a platform primitive.
