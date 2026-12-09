---
layout: post
title: "Streaming Conversations: The Agent Session Showcase"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [agent-sessions, streaming, websocket, showcase, quarkus]
---

# Streaming Conversations: The Agent Session Showcase

The agent session runtime landed back in #642 — open a named session, query it, clear history, close it. The streaming simulation API followed in #645. What was missing was a way to *see* it working. Today I built the showcase that makes the lifecycle visible.

## The parallel step annotation bug

Before the showcase work, a quick fix. During the #779 code review, I noticed that `Walker.resolveOne` hardcodes `annotations: []` on parallel steps — the only step kind that does this. Every other structural step (block, race, select, barrier, quorum, match, try-catch, if-else) correctly passes through `stepAnns` and `mergedDecorators`. An `#@audit(PII)` placed directly on a `- parallel:` step was silently discarded during resolution.

Two-line fix: `decorators` became `decorators: mergedDecorators`, `annotations: []` became `annotations: stepAnns`. The test mirrors the existing pattern from the `Walker.resolve` with `rawYaml` test — a preceding step so the annotation maps to the second step (the parallel), not to document level.

## REST + WebSocket: the right transport for each job

The showcase needed streaming — word-by-word text appearing in a chat bubble as the agent "responds." The question was how to get the data from the Quarkus server to the browser.

The session lifecycle has two distinct communication patterns. Open, clear, and close are request-response operations — you send a command, you get a result. Streaming queries are server-push — the server sends dozens of text-delta events over several seconds. Using WebSocket for lifecycle would have meant inventing request-response correlation (message IDs, response matching) on top of a streaming transport. That's reinventing REST, poorly.

Both transports were already Quarkus dependencies in the example server. The split fell out naturally:

- **REST** for lifecycle: `POST /api/sessions/{name}` (open), `POST /api/sessions/{name}/clear`, `DELETE /api/sessions/{name}` (close)
- **WebSocket** at `/ws/session/{name}` for streaming queries: client sends `{"user":"..."}`, server streams `{"kind":"text-delta","text":"word "}` events at 30ms intervals, then `{"kind":"invocation-complete",...}`

![Agent session architecture — REST for lifecycle, WebSocket for streaming](images/2026-12-09-agent-session-arch.svg)

## The server side

`DemoSessionManager` is intentionally simple — a `ConcurrentHashMap<String, DemoSession>` where each session tracks a counter and cycles through five canned responses. The responses are themed as a software engineering assistant: project overview, architecture recommendation, testing strategy, performance tips, deployment checklist. Each is 50-80 words, long enough for visible streaming at 30ms per word (~2-3 seconds), short enough not to bore.

`clear()` resets the counter. This is the key demo moment: query twice, see different responses (the counter advances). Clear. Query with the same prompt. See the first response again — proving the history is gone.

`AgentSessionSocket` does the streaming. For each query, it splits the response on whitespace and sends each word as a separate `text-delta` JSON message with a 30ms `Thread.sleep` between them. At the end, it sends `invocation-complete` with token counts and duration. The WebSocket endpoint uses `quarkus-websockets-next` — the same `@WebSocket(path = ...)` and `@OnTextMessage` pattern as the terminal WebSocket already in the codebase.

## The chat UI

The showcase page lives in `examples/samples/Scenarios/Agent Sessions` — a grid layout with three panels. The header row has Open/Clear/Close buttons and a status indicator. The main panel is a scrollable chat area with styled bubbles: user messages right-aligned with accent background, agent responses left-aligned with neutral background, system messages (session opened, history cleared, session closed) centered and italic. The sidebar shows session info — message count, token usage, duration — and four suggestion chips for the walkthrough.

During streaming, the agent bubble starts at reduced opacity and fills word by word as `text-delta` events arrive. When `invocation-complete` lands, the bubble goes full opacity and the input re-enables. It's a small visual detail but it makes the streaming feel alive rather than just fast text insertion.

## What it opens up

The showcase is static — canned responses cycling through a counter. But the architecture (REST lifecycle + WebSocket streaming, backed by a `SessionPipeline` interface) is the same infrastructure that a real LLM integration would use. Swap `DemoSessionManager` for a pipeline that calls Claude's API, and the same chat UI shows real streaming responses. The showcase is the demo; the architecture is the production path.
