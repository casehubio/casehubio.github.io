---
layout: post
title: "Two Cancellation Mechanisms, One Volatile Flag"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [speech, concurrency, testing]
---

# Two Cancellation Mechanisms, One Volatile Flag

The avatar speech pipeline runs LLM inference and TTS synthesis on virtual threads inside `TurnExecutor`. A user can interrupt a turn mid-flight — maybe they started talking over the assistant, maybe the WebSocket connection dropped. The cancellation mechanism uses two independent paths: a `volatile boolean turnCancelled` flag for cooperative checks at each processing step, and `Future.cancel(true)` to interrupt the thread when it's blocked in a call that hasn't reached a check yet.

The interesting part is how these two paths interact across three distinct scenarios.

**Mid-streaming cancel** is the most common case. The streaming LLM generator calls a sentence callback for each chunk. Between chunks, the callback checks `turnCancelled` and returns early. Any TTS futures already submitted get `cancel(true)`. The turn ends with `TurnComplete(cancelled=true)` — the client knows to stop playback.

**Pre-LLM cancel** is the one that caught my attention. There's no explicit `turnCancelled` check before the LLM call in the non-streaming path. Instead, `Future.cancel(true)` interrupts the thread, and the interrupt propagates up through whatever blocking call is in progress. If the prompt assembler is doing I/O, the `InterruptedException` wraps in a `RuntimeException` and jumps straight to the catch block — which checks `turnCancelled` and suppresses the error. The LLM is never called. The exception IS the control flow.

**Concurrent cancel from another thread** exercises the volatile visibility guarantee. A polling thread sets the flag; the executor thread sees it at the next check point and skips TTS processing. The response text still gets added to conversation history — a design choice, not a bug. The LLM work is done; discarding the text would create a gap in context for the next turn.

![TurnExecutor cancellation paths](images/2026-12-04-mdp18-cancellation-paths.svg)

The tests use `CountDownLatch` for cancel timing and `CompletableFuture` as a completion signal. The usual pattern — calling `future.get()` to wait for the task to finish — doesn't work here because `cancel(true)` makes `get()` throw `CancellationException`. Instead, the text sink completes a `CompletableFuture` when it sees `TurnComplete`, which is the last thing the finally block sends regardless of cancellation state. A fourth test cancels a turn, then runs another — proving the volatile flag resets cleanly between turns.

One thing the review surfaced: `executeUserTurnBlocking` catches `InterruptedException` and `ExecutionException` but not `CancellationException`. Not a problem today — no call site uses the blocking method for a turn it intends to cancel — but worth knowing if the API evolves.
