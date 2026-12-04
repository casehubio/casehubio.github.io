---
layout: post
title: "Dead Code That Killed the Reactor"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [quartz, event-dispatch, cross-transaction, ci-latency]
---

# Dead Code That Killed the Reactor

The `CheckpointIntegrationTest` in agency/engine-adapter passes in standalone. In the casehub-all reactor, it fails — the case stays RUNNING and never completes, timing out after 10 seconds on all three retries. The error behind the timeout: `EventLog not found: id=5`.

The investigation started at the wrong end. The issue reported "No message codec for type: CaseContextChangedEvent" — which turned out to be a suppressed exception inside Awaitility's timeout stack trace, a symptom rather than the cause. The real failure was four lines of dead code in `QuartzWorkerExecutionManager.submit()`:

```java
EventLog eventLog =
    eventLogRepository
        .findById(eventLogId)
        .orElseThrow(() -> new RuntimeException("EventLog not found: id=" + eventLogId));
```

The variable `eventLog` is assigned but never read. Only `eventLogId` is passed to `scheduleQuartzJob()`. The lookup is validation-by-reflex — someone wrote it to confirm the EventLog exists before scheduling, then never used the result.

In standalone engine tests, this code never runs. The in-memory `CompositeWorkerExecutionManager` handles worker execution without touching Quartz. In the casehub-all reactor, `casehub-engine-scheduler-quartz` is on the classpath, so Quartz takes over — and the lookup fails because the EventLog was persisted in the caller's transaction but isn't visible yet on the Quartz virtual thread.

![Event dispatch paths and the fix](images/event-dispatch-paths.svg)

The fix is three deleted lines. Remove the lookup, remove the unused `eventLogRepository` field, remove the now-orphaned imports. The caller already committed the EventLog — it doesn't need to be re-fetched before scheduling.

A second change makes `DirectDispatchRegistrar` tolerant of missing optional handler beans. The registrar injects every handler with hard `@Inject` — if any one bean can't be resolved (say, `CbrCacheEvictionHandler` in a module that doesn't have CBR routing), the entire registrar fails. All direct dispatch registrations fail with it, including the critical `CaseContextChangedEvent` handler. Switching the optional handlers to `Instance<>` lets the core event paths register regardless of which optional modules are present.

The interesting part is how the standalone/reactor split hides the bug. Engine CI runs with an in-memory execution manager — Quartz is never activated. The agency repo's own CI runs against installed engine artifacts where `DirectDispatchRegistrar` initialises fine because all handler beans are present. Only the casehub-all reactor, which assembles modules from source with a different CDI bean graph, hits both issues at once: Quartz active, optional handler beans absent, cross-transaction EventLog lookup failing. Three independent conditions that only intersect in the full reactor build.r
