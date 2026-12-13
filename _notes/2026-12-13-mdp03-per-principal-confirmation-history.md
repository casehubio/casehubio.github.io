---
layout: post
title: "Per-Principal Confirmation History"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, confidence, graduated-autonomy, confirmation]
series: issue-1122-adaptive-intent-pipeline
---

# Per-Principal Confirmation History

Confidence bands today are namespace-scoped. The calibration store tracks precision per band per namespace — if the AUTO_EXECUTE band for banking has poor precision, the threshold rises for everyone. But a user who has confirmed "check balance" fifty times without a single rejection is a different signal than a user encountering it for the first time.

Graduated autonomy needs per-principal history. The system should know: for this user, for this intent, how many confirmations versus rejections? What were the last few decisions?

## The SPI

`ConfirmationHistoryStore` sits alongside the existing `CalibrationStore` in `platform-api`. Where `CalibrationStore` tracks precision per namespace (global), this tracks individual decisions per user:

```java
public interface ConfirmationHistoryStore {
    void record(ConfirmationRecord record);
    long confirmationCount(String principalId, String intentName, String namespace);
    long rejectionCount(String principalId, String intentName, String namespace);
    List<ConfirmationRecord> lastDecisions(String principalId, String intentName,
                                           String namespace, int count);
}
```

The key space is `(principalId, intentName, namespace)` — deliberately not just `(principalId, namespace)`. A user who always confirms "check balance" might consistently reject "transfer funds" in the same namespace. Intent granularity matters for band promotion.

`ConfirmationRecord` carries the decision (`CONFIRMED` or `REJECTED`) and an `Instant` timestamp. The timestamp is there for the band promotion algorithm — decay over time, recency weighting, the same pattern that drives namespace frequency scoring in the reflex evaluator.

## Where it fits

![ConfirmationHistoryStore in the feedback pipeline](images/confirmation-history-pipeline.svg)

The existing feedback path already works: `IntentFeedback.confirm()` takes a resolved intent and registers the phrasing as a variation for mechanical matching. The confirmation history store sits beside that — same trigger event, different concern. IntentFeedback improves *matching coverage*. ConfirmationHistoryStore improves *confidence personalisation*.

The in-memory implementation uses a `ConcurrentHashMap` keyed by the triple, with `CopyOnWriteArrayList` per key. Thread-safe reads without locking, snapshot-based queries. The `lastDecisions` method snapshots before slicing to avoid a race between `size()` and `subList()` under concurrent writes.

## What this unlocks

The band promotion/demotion algorithm can now answer: should this user get AUTO_EXECUTE for this intent? If Alice has confirmed "check balance" thirty times with zero rejections, promoting her from CONFIRM to AUTO_EXECUTE is a data-backed decision. If Bob has rejected "transfer funds" twice in the last five interactions, demoting him from CONFIRM to ESCALATE is equally grounded.

The global calibration store still matters — it sets the floor. Per-principal history adjusts within that floor, never below it. A namespace with globally poor precision stays cautious regardless of individual track records.
