---
layout: post
title: "The Turn That Blocked the Socket"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [speech, websocket, concurrency, audit]
---

# The Turn That Blocked the Socket

The avatar speech pipeline worked end-to-end — voice in, LLM response, TTS out, lip-synced 3D avatar. It also had a WebSocket callback thread blocked for up to 120 seconds per turn, an unsynchronised `ArrayList` read from three threads, and segments that played in whatever order the TTS pool happened to finish them. The November audit found 21 findings. This was the last child issue of that epic, and by far the largest.

The root problem was structural: `TurnExecutor` mixed per-turn state (cancel flag, segment count, estimated duration) with per-session state (conversation history, executor pools) and ran everything through a single shared volatile boolean for cancellation. A new turn didn't cancel the old one — it just flipped a flag and hoped.

![Turn pipeline before and after](images/turn-pipeline-before-after.svg)

## Per-Turn State Objects

The fix was to give each turn its own identity. A `Turn` gets a `CancellationToken` — a simple volatile boolean wrapper — and a `SegmentBuffer` that pre-allocates one `CompletableFuture<Runnable>` slot per sentence. TTS tasks from the 2-thread pool complete their slot when synthesis finishes. A drain thread iterates the slots in index order, calling `join()` on each — head-of-line blocking, but audio has to play in order anyway. The buffer's `cancelRemaining()` completes all unfilled slots exceptionally so the drain unblocks immediately on cancellation.

The key insight: `CompletableFuture` is the right primitive here because it separates production (TTS thread completes a slot) from consumption (drain thread sends in order). An `ArrayBlockingQueue` would have needed explicit ordering logic. The futures are inherently indexed.

## The Blocking Problem

`SpeechSession.handleStop()` called `turnExecutor.executeUserTurnBlocking()`, which blocked the WebSocket callback thread for the entire turn — STT finalisation, LLM invocation, TTS synthesis. During that time, no other WebSocket messages could be processed: no audio frames, no stop commands, no playback-complete acknowledgements.

Removing `executeUserTurnBlocking()` and making all turns non-blocking was straightforward — the method already submitted to a single-thread executor and called `.get()`. Dropping the `.get()` was the fix. But it cascaded through every test that assumed synchronous execution. The tests needed `CopyOnWriteArrayList` for their message sinks and Awaitility waits before assertions that depended on turn completion.

## Wiring the Dormant YAML

The audit found that `avatar.yaml` could declare endpoint detection and barge-in settings, but the compiler ignored them entirely. The spec records existed (`EndpointDetectionSpec`, `InterruptSpec`), the `SpeechSession` had `withEndpointPolicy()` and `withCannedResponses()` withers — but nothing connected the two. Zero callers.

The epic rule said "unwired surface is wired, not deleted." So we threaded it through: `AvatarCompiler` extracts the specs into `CompiledAvatar`, `AvatarRecorder` pulls them out as `RuntimeValue`s, `SpeechAvatarProcessor` registers them as CDI beans, and `SpeechWebSocket.onOpen()` constructs a `SilenceEndpointPolicy` and pre-synthesises canned responses when the specs are present. The code review caught that `SilenceEndpointPolicy` accepted a `silenceThresholdMs` parameter but never used it — the first draft returned `ENDPOINT_DETECTED` on the very first empty partial after speech, regardless of silence duration.

## VisemeMapping and the Contiguous Frame Problem

Seven IPA phonemes (`h`, `j`, `ɡ`, `ɜ`, `ɚ`, `ɐ`, `ɾ`) mapped to silence because they weren't in the lookup table. Stress marks (`ˈ`, `ˌ`) and length marks (`ː`) also hit the default "sil" fallback. These are common enough in English phoneme sequences that viseme output had visible gaps.

The min-duration enforcement had a subtler bug: when frames were contiguous (each started exactly where the previous one ended), extending a short frame was capped by the next frame's start time — which was zero extra milliseconds. The fix shifts subsequent frames forward when extending, cascading through the timeline.

## Client-Side Fixes and JS Testing

The client's end-of-turn detection depended on TalkingHead processing marker callbacks, which only fired when `r.words` was set on the audio chunk. Segments without visemes — Kokoro without espeak, non-first streaming chunks — never triggered the end-of-audio callback. The safety timer (10 seconds, unconditional) fired mid-speech on long replies and sent duplicate `playbackComplete` messages on short ones.

We set `r.words` to an empty-string array on every `isFinal` frame so the marker always fires, added a `_playbackCompleteSent` guard against duplicates, and gated the safety timer on `turnComplete && hasAudioSegments`. A new `StopPlayback` protocol message lets the server tell the client to clear queued audio on cancellation — both sides agree the old turn is dead.

For testing, we extracted the state logic (`checkTurnFinished`, `shouldArmSafetyTimer`) into a dependency-free `avatar-state.mjs` module and tested it with vitest. The main component imports `three` and `talkinghead` at the top level, which vitest can't resolve — the extraction was the only way to test the state machine without a browser.

## What This Closes

This was the last of 17 child issues in the November audit epic. The audit found 157 findings across 103k lines of Java. Every finding was either fixed with a regression test or closed with a stated reason. The codebase now has per-turn state isolation, ordered segment delivery, cooperative cancellation with client-side awareness, bounded thread-safe conversation history, server-side floor expiry, and endpoint detection wired from YAML to runtime. One follow-up remains: the speaker identity supplier binding in the cognition path, where `SpeechWebSocket.onOpen()` constructs two sessions and the subject supplier is bound to the discarded one.
