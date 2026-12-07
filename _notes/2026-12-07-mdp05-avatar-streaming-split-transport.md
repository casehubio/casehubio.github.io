---
layout: post
title: "Giving the Avatar a Voice — Token by Token"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [avatar, streaming, eventstream, pushsource, web-components, lit]
---

# Giving the Avatar a Voice — Token by Token

The avatar had a problem that was invisible in demos and obvious in conversation: the LLM response arrived as a single block of text. You'd type something, wait a few seconds, and the entire reply appeared at once. No typing effect, no sense of a response forming. The 3D head would start speaking before you'd finished reading.

The fix was straightforward in concept — stream tokens as they arrive — but the transport architecture made it interesting.

## The transport question

The avatar's communication was a raw WebSocket carrying everything: text commands upstream, LLM responses downstream, mic audio as binary frames, TTS audio back, phoneme timing for lipsync. One connection, one protocol. It worked, but it sat outside the platform's push infrastructure entirely. Every other real-time component in mosaic uses `EventStream` from pages-data — topic-based event subscriptions with connection pooling, sequence tracking, and automatic reconnection. The avatar was the exception.

The obvious move was to put everything through EventConnection. I tried that direction first in the design, and the review caught the flaw: EventConnection is JSON-only. Its `handleMessage` calls `JSON.parse` on every incoming frame. Binary audio — both upstream mic frames and downstream TTS chunks — would need base64 encoding. That's a 33% size increase on every audio frame, continuous encode/decode CPU cost, and an entirely unnecessary overhead on a path that already works with native `ArrayBuffer` transfer.

## The split

The design that survived review splits into three transports, composed inside a single `AvatarStreamController`:

![Avatar split transport architecture](images/avatar-split-transport.svg)

**EventStream** handles all the JSON events — token deltas, final responses, speech recognition partials, timing metrics, errors. It subscribes to two topics per session: `avatar:{sessionId}:text` and `avatar:{sessionId}:meta`. Connection pooling via `EventStreamPool` means if a dashboard embeds the avatar alongside other push-driven components, they share one WebSocket.

**REST** handles upstream text commands. `sendText` is a POST, not a WebSocket message. This means text input works identically whether the audio WebSocket is connected or not — text-only mode gets it for free.

**Raw WebSocket** handles binary audio in both directions. Mic frames go up as `ArrayBuffer`. TTS audio comes back as binary frames. Phoneme timing arrives as JSON text frames on the same connection, always preceding the matching audio frame — WebSocket message ordering guarantees the lipsync pairing.

The key insight from the review: the design initially used `EventStreamController` (the Lit ReactiveController wrapper around EventStream). That doesn't work for two reasons. First, `EventStreamController` calls `host.addController(this)` — but `AvatarStreamController` is itself a `ReactiveController`, not a host. You can't nest controllers that way. Second, and more critically: `EventStreamController` exposes events via `latest`, and with `batchEvents: true`, multiple events in one `requestAnimationFrame` frame overwrite `latest`. At 30-50 tokens per second, you silently drop tokens. We use `EventStream` directly, processing each event synchronously in the `onChange` callback before the next one overwrites it.

## Delta accumulation

The streaming model reuses the existing `ConversationTurn` type. Each token delta appends to a partial avatar turn. The `response` event (carrying the full text) finalises it. This mirrors exactly how user speech recognition already works — `partial` events replace text, `transcript` finalises — so the transcript component renders both directions with the same styling and animation logic.

The interesting edge case is interruption: the user starts speaking while the avatar is still streaming. When a user `partial` arrives mid-stream, the controller finalises the in-progress avatar turn at whatever text it has accumulated, creates a clean turn boundary, then starts the user's partial. Any trailing avatar deltas from the race window (the backend hasn't received `stop` yet) get a new avatar turn via backward scan — they don't corrupt the finalised one.

## What it changes

The avatar package went from two overlapping session classes (`AvatarSession` as an EventTarget, `AvatarWsController` as a ReactiveController) to one `AvatarStreamController` that owns both transports. The panel implements `AvatarStreamHost` and passes data properties to its children. Transcript and avatar are now purely presentational — they take `turns` and `audioQueue` as properties with no controller dependency. Speech and controls take the controller for commands but nothing else.

The SSE transport option from the issue description lands separately as a pages-level enhancement. Because the avatar programs against `EventStream`, it'll get SSE support with zero code changes when pages adds it.
