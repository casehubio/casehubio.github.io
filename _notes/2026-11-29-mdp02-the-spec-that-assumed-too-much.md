---
layout: post
title: "The Spec That Assumed Too Much"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/ledger]
tags: [credibility, anti-gaming, attestation, enricher]
---

# The Spec That Assumed Too Much

The anti-gaming dashboard needs to know how credibility flags distribute across attestations — how many are `COLLUSION_SUSPECT`, how many `SUPPRESSED`, over what time window. The design spec for the eidos observability work stated this plainly: "persisted credibility signals — `CredibilityFlag` values already stored on attestations."

Except they weren't stored. `CredibilityFlag` existed only as a compute-time concept inside `AttestorCredibilityPolicy.CredibilityAssessment` — evaluated during trust scoring and immediately discarded. No column, no field, no persistence. The spec assumed a storage layer that didn't exist.

This is the kind of assumption that survives design review because it sounds right. CredibilityFlag is a ledger enum. Attestations are ledger entities. Of course the flags are stored on attestations. We checked with `ide_find_references` and confirmed: `CredibilityFlag` appeared in exactly three places — the enum definition, the `CredibilityAssessment` record, and `TrustScoreComputer` checking for `INSUFFICIENT_DATA`. All compute-time. Zero persistence.

## Two layers, not one

The original issue asked for a query SPI. What we actually needed was two things: a write path that captures the flags at attestation persist time, and a read path that queries them.

For the write path, the attestation enricher pipeline already existed — `LedgerAttestationEnricher` runs at save time, populates the `relevanceSnapshot` JSON. We added `CredibilityFlagEnricher` as a new enricher at priority 60. It calls `AttestorCredibilityPolicy.assess()` on the attestor and stores any non-empty flag set as a comma-separated string in a new `credibility_flags` column.

This captures a point-in-time snapshot: the credibility assessment *at the moment the attestation was recorded*. An attestor's credibility status might change later — maybe they accumulate more flags, or a collusion investigation clears them — but the attestation carries the assessment that was current when it was written. For a dashboard showing "how often are attestations flagged," this is exactly the right grain.

![Credibility flag data flow — write and read paths](images/credibility-flag-data-flow.svg)

## The query side

The `CredibilityFlagQuery` SPI is a single method:

```java
Map<CredibilityFlag, Long> countByFlag(String tenancyId, Instant since);
```

The JPA implementation uses a `@NamedQuery` that selects `a.credibilityFlags` (the raw TEXT strings) for attestations with non-null flags in the time window, then counts in Java via `CredibilityFlagParser`. We chose Java-side counting over SQL `GROUP BY` because the flags are comma-separated in a single column — an attestation can carry multiple flags, and splitting text in SQL is database-specific.

The parser handles enum evolution: if a future version removes or renames a flag, stored values that no longer match a constant are logged as a warning and skipped, rather than crashing the dashboard. This came out of code review — the original `valueOf()` call would throw `IllegalArgumentException` on any unrecognised value, taking down the entire query for a single stale row.

## What shapes the design

The `CredibilityFlagEnricher` only fires when a real `AttestorCredibilityPolicy` is configured. The default is `NoOpAttestorCredibilityPolicy`, which returns `NEUTRAL` for everyone — no flags, nothing stored. The enricher is present in the pipeline but inert until eidos (or another consumer) provides a real credibility policy that actually assesses attestors.

This means the column exists on every attestation, but it's null until the credibility infrastructure is wired up. The query returns an empty map. No waste, no noise — just a slot waiting for data to flow through it.

The CDI ladder follows the established four-tier pattern: SPI in `api/`, NoOp in `ledger-core/`, JPA `@DefaultBean` in `runtime/`, InMemory `@Alternative @Priority(1)` in `persistence-memory/`. Spring Boot wiring is deferred to a follow-up issue.
