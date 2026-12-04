---
layout: post
title: "The No-Op That Accumulates"
date: 2026-12-02
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [checkpointing, event-log, engine-adapter, persistence]
---

# The No-Op That Accumulates

Stale checkpoints are a quiet failure mode. A pattern execution runs to completion -- `Complete`, `Failed`, `Cancelled` -- and the checkpoint that tracked its progress stays behind in the event log. If the same case/pattern combination re-runs, `findLatest()` returns the stale checkpoint, and the driver resumes from a completed execution instead of starting fresh.

The fix from the engine-hosted pattern workers work was half the story. That work added the `DeleteFn` callback to `CheckpointingListener` and wired `PatternWorkerFunctionHandler` to pass `checkpointStore::delete` for fresh runs. The plumbing was correct -- on any terminal `TerminationDecision`, the listener calls `deleteFn.delete(caseId, patternId, tenancyId)`. But the method it called was a no-op:

```java
public void delete(UUID caseId, String patternId, String tenancyId) {
    LOG.log(System.Logger.Level.DEBUG,
            () -> "Checkpoint deletion requested — no-op until "
                  + "EventLogRepository supports delete");
}
```

The gap was in the persistence layer. `EventLogRepository` had `findByCaseAndWorkerAndType` but no matching delete. Same parameters, same semantics, different verb.

![Checkpoint deletion flow](images/checkpoint-delete-flow.svg)

The SPI change was a default no-op on `EventLogRepository` -- backward compatible, any existing implementation that doesn't override it behaves exactly as before. Three backends got real implementations: `InMemoryEventLogRepository` removes entries under write lock with `removeIf`, and both JPA backends use a bulk `DELETE FROM EventLogEntity` query. The contract test verifies the essential invariant: matching entries are removed, non-matching entries survive.

The interesting constraint is that checkpoints are transient operational state. There's no audit or compliance requirement to retain them after terminal completion -- they exist only to support resume, and once execution is terminal there's nothing to resume. Hard delete is the right call. A soft-delete flag would add column complexity and query overhead for a retention policy nobody needs.

One method on the SPI, one line replacing the stub, and stale checkpoints stop accumulating. The kind of change where the design work was already done -- the `DeleteFn` SPI proved that someone had thought through the lifecycle correctly, they just couldn't reach the persistence layer yet.
