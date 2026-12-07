---
layout: post
title: "The Race You Can't See Until You Join"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [summarisation, concurrency, tenant-safety, failure-isolation]
---

# The Race You Can't See Until You Join

The summarisation pipeline's `SummarisationRunner` has a `synchronized` tick method. It reads state, invokes the summariser, writes the new state. Thread-safe, right?

Not when the summariser is async. The `synchronized` keyword releases the monitor when the method returns — and the method returns a `CompletionStage` before the summariser has completed. The `thenAccept` callback that writes state runs on whatever thread the future completes on, outside the lock. A second tick enters, reads stale state, and the first tick's state update is overwritten.

The fix is deceptively simple: `.join()` inside the monitor. The entire read→summarise→write→publish sequence completes under one lock acquisition. The returned `CompletionStage` is always already-completed. This works because CaseHub runs on virtual threads — blocking is free, and callers like `PipelineTickScheduler` already `.join()` the result anyway.

![State race before and after](images/state-race-before-after.svg)

What made this invisible: every in-repo summariser completes synchronously. The `thenAccept` runs immediately on the calling thread, which still holds the monitor. The race only manifests with a genuinely async summariser that completes on a different thread after a delay. No existing test exercised that path.

## The Bus That Kills Its Own Messengers

`EventStreamBus.publish()` iterates subscribers synchronously. If subscriber N throws, subscribers N+1 through M never see the event. Worse: the exception propagates up into the runner's `thenAccept`, which triggers the `onFailure` handler — reporting the entire summarisation as failed even though it succeeded and earlier subscribers already received the output. A successful summarisation that also fires `onFailure` is a double-apply risk on retry.

The fix is a try-catch per subscriber. Log it, continue. A pub/sub bus should isolate its subscribers from each other — the publisher should not care if a downstream consumer has a bug.

## Partitions That Never Forget, Tenants That Were Never There

Three related findings share a root cause: the pipeline accumulates state without lifecycle management.

`SummarisationRunner` had no `evictState()`. `KeyedSummarisationRunner` had one, but it only cleared the in-memory map — the backing `StateStore` still had the entry, and the next tick would reload it. `PartitionedObservationService` cached remembered partition results on first drain and never re-drained, even when new events arrived. And both `PartitionedObservationService` and `ChannelEventAdapter` hardcoded `tenancyId = null` in every `LevelEvent` they created, even though the tenant identity was available on the source event.

The eviction fix adds `StateStore.delete()` as a default no-op method (backward compatible), then has both runners call it from `evictState()`. The tenancy fixes extract the ID from the source event. The remembered partition fix checks whether the accumulator has new events since the last cached result and re-drains when it does.

## Fail Closed, Not Open

`ObservationPipeline` strips `AnnotatedSection` wrappers in its `unwrap()` step — exposing the full inner content regardless of whether any `PerceptionFilter` evaluated the section's capability tags. With no filter in the pipeline, every gated section passes through at full resolution. The security default should be the opposite: unprocessed capability-gated sections are dropped, not unwrapped.

The fix: `AnnotatedSection` instances with non-empty `requiredTags` that survive all filter stages without being processed are removed from the output. Sections with empty tags (no capability gate) still unwrap normally.

## The Structural Win

The issue body noted that the drain→compact→invoke→handle block was copied five times across the two runners. Collapsing these into a shared `completeSummarisation` + `publishOutputs` pattern in each runner meant the state race fix, the subscriber isolation, and the output processing all have one implementation site instead of five. The diff removes more lines than it adds — always a good sign when fixing bugs.

The pipeline now handles its lifecycle boundaries: state can be evicted, tenancy is preserved, subscribers are isolated, and the security default is closed. Eleven findings, one branch, net negative line count.
