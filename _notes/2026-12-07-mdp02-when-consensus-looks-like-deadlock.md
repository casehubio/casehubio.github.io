---
layout: post
title: "When Consensus Looks Like Deadlock"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [audit, conversation, convergence, projection, orchestration, epistemic]
series: issue-564-activate-quarkus-ext
---

# When Consensus Looks Like Deadlock

Nine bugs across six packages in agency-core's conversation infrastructure. The common thread: the code worked for the typical message sequence but broke when the same data appeared in a different order or from an unexpected sender.

## The Evaluation Order Problem

The convergence policy `structural()` checked DEADLOCK before CONSENSUS. When two agents both acknowledge a point with similar wording — "agreed, we should use approach X" — the Jaccard similarity is high, the similarity threshold fires, and the policy reports DEADLOCK. But all points are established. The conversation has converged. The agents just happen to agree in similar words.

The fix reorders the evaluation: staleRounds guard first (prevents divide-by-zero when staleRounds is zero), then CONSENSUS (all points established?), then DEADLOCK (high similarity but unresolved points?), then DIMINISHING_RETURNS.

![Evaluation order before and after — CONSENSUS now takes precedence over DEADLOCK](images/conversation-evaluation-order.svg)

A related problem: `jaccardSimilarity()` returned 1.0 for two empty sets. Mathematically debatable — the convention in NLP is 0.0 — but the practical effect was clear. Messages with no body content (metadata-only protocol messages) produced perfect similarity, triggering false DEADLOCK detection.

`ConversationRules` had the same blind spot from the other direction. It fired a "convergence detected" advisory whenever signal confidence exceeded the threshold, without checking the state. A DEADLOCK signal with high confidence would announce convergence. The fix gates on CONSENSUS or CONVERGING state before firing the advisory.

## Reply Routing: State Before Type

`ConversationProjection.handleDomain()` decided whether a message creates a new point or responds to an existing one by calling `isPointInitiator(entryType)`. The problem: `DefaultConversationProjection` returns true for every non-infrastructure type. When agent B replies to agent A's point with the same entry type, the projection calls `createPoint()`, which overwrites the existing thread.

![Before: reply with a point-initiating entry type overwrites the thread. After: state check routes to respondToPoint](images/conversation-threading-fix.svg)

The fix checks state before consulting the entry type hook. If the message's `correlationId` matches an existing point, it routes to `handlePointResponse()` regardless of what `isPointInitiator()` returns. The entry type hook still controls whether a genuinely new message creates a point — it just no longer overrides evidence from state.

## Epistemic Common Ground: Who Counts as an Acknowledger?

`CommonGroundAnalyser.buildContext()` had two related problems. First, the point's author was counted as an acknowledger of their own point. If agent A creates a point and later sends DONE on it, `acknowledgedBy` included agent A. The `explicitAcknowledgement` rule with threshold 1 would then classify the point as ESTABLISHED based solely on the author's self-acknowledgment — no other agent needed to agree.

Second, disputes were sticky. If agent B sends DECLINE (dispute) then later sends DONE (acknowledging), `disputedBy` still contained agent B alongside `acknowledgedBy`. The agent appeared to simultaneously dispute and acknowledge the same point.

The fix identifies the author from the first thread entry and excludes them from `acknowledgedBy`. When a sender acknowledges (DONE or RESPONSE), they're removed from `disputedBy` — the later action supersedes the earlier position.

## The Orchestrator Couldn't Address Anyone

`ConversationOrchestrator.extractContext()` hardcoded null for `targetId` and empty string for `entryType`. The `AddressedTurnPolicy` matches targetId against participant roles — with a null target, it returned an empty list every time. The turn policy existed, it was tested in isolation, it worked. But the orchestrator never gave it real data.

The fix adds `extractMeta(MessageView)` as a public method on `ConversationProjection` — exposing the sentinel-aware metadata parsing that the projection uses internally. The orchestrator reads target from `MessageView.target()` (which we also fixed the `ConversationChannelAdapter` to pass through) and entryType from the metadata.

## Terminate Meant Nothing

`ConversationOrchestrator.converse()` reset `terminated = false` on every call. External termination via `terminate()` was ignored — calling it before `converse()` had no effect, and the outcome was `Complete("Queue drained")` instead of anything indicating cancellation. We added `TerminationDecision.Cancelled` to the sealed hierarchy and wired it through the execution driver, the accountability listeners, and the swarm outcome recorder.

## Sequential Dispatch Hides Behind Parallel Names

`FanIn` and `Barrier` both ran a sequential loop — invoke agent, wait for result, dispatch, next agent. If agent 1 blocks, agents 2 through N wait. For `FanIn` this defeats the purpose (results should stream as they arrive). For `Barrier` the collection phase was sequential even though the semantics require "all invoke, all complete, then dispatch."

Both now submit invocations via `CompletableFuture.supplyAsync()`. FanIn dispatches inside each future (result arrives, dispatch fires). Barrier waits for all futures to complete, then dispatches results in order.

## What the Audit Keeps Finding

The November audit found five bugs in stigmergy and cognition. This batch found nine in conversation and convergence. The pattern is the same: code that works for the first message, the first agent, the common entry type, the non-empty set. The bugs live in the second message with the same correlationId, the author who also acknowledges, the conversation where everyone agrees in similar words. The interesting thing isn't that the bugs exist — it's that the tests didn't prevent them. Each test validated the API contract in isolation. None of them composed the operations in the order that reveals the structural assumption.
