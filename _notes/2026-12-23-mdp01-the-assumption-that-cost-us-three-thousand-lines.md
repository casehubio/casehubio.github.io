---
layout: post
title: "The Assumption That Cost Us Three Thousand Lines"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [langchain4j, agent-infrastructure, architecture, caching, benchmark]
---

# The Assumption That Cost Us Three Thousand Lines

Six months ago, while designing CaseHub's agent infrastructure, I was told that LangChain4j's Anthropic client didn't support prompt caching. So we built our own. Per-vendor SDK backends for Anthropic, OpenAI, Gemini, Ollama — each calling vendor APIs directly, each managing its own message mapping, its own cache markers, its own streaming translation. A custom `AgentBackend` SPI with both stateless and stateful primitives. A `ToolUseLoop` reimplementing what LangChain4j's `ToolService` already did. About 3,300 lines of code that existed because of a single wrong assumption.

LangChain4j had Anthropic cache support since 1.17.0. June 2026. We started building our custom `AnthropicNativeChatModel` in October. We were on 1.19.0 the entire time — caching was right there, one builder flag away: `.cacheSystemMessages(true)`.

## What the investigation found

We mapped the actual usage across all 12 CaseHub repos. The pattern is the same everywhere: build a prompt, call the LLM, get text back, parse it with domain-specific code. No consumer uses `AgentBackend` directly — they all go through `AgentProvider` or `ChatModel`. The CLI subprocess backends have zero production consumers. The custom `ToolUseLoop` has exactly one consumer (engine), and it's 119 lines reimplementing a 4,770-line `ToolService`.

The investigation also confirmed what CaseHub genuinely adds over LangChain4j:
- **Session pooling** with elastic scaling, pre-warming, clearing policies
- **AIMD admission control** — the same algorithm TCP uses for congestion control, applied to LLM rate limiting
- **Batch execution** on virtual threads with 429 retry and adaptive backoff
- Turn counting, token estimation, idle eviction

LangChain4j has `ChatMemory`. CaseHub has production lifecycle. That's the real value — not the vendor SDK wrapping.

## The benchmark that settled it

I ran a counting test: N concurrent agents, each counting to 5, through both paths. The agents do nothing interesting — they just respond with the next number. The point is throughput and scaling, not content.

![Before/After architecture and benchmark results](images/langchain4j-alignment-before-after.svg)

At 50 concurrent agents, `ChatModel.chat()` with `enablePromptCaching(true)` completed in 3.2 seconds. The CLI sticky subprocess approach — one process per session, messages piped through stdin — took 40.6 seconds. Cold starts alone hit 18 seconds average as 50 processes fought for resources.

The latency trend is the telling part. ChatModel starts at 1.3 seconds (first call, no cache) and drops to 350ms by turn 5 — the growing conversation prefix hits the content-addressed cache. CLI stays flat at ~2 seconds because there's no replay — the subprocess holds state — but the per-process overhead dominates.

The ChatModel path didn't even flinch going from 3 agents to 50. Same 3-second wall time. The API handles concurrency without CaseHub managing any processes.

## What changes

`AgentBackend` as an SPI goes away. Per-vendor modules go away. The CLI subprocess backends go away. `AgentProvider` dissolves into `RoutingChatModel` (stateless) and `SessionPipeline` (stateful). Consumers use standard LangChain4j `ChatModel.chat()`. About 3,300 lines deleted, ~300 lines written.

The session infrastructure stays intact. `SessionPool`, `ManagedSession`, `SessionPipeline`, clearing policies, AIMD — all unchanged. The only thing that changes inside is what `AgentSession.query()` calls: `ChatModel.chat()` with the accumulated message list instead of piping a message to a subprocess.

One gap: LangChain4j's `AnthropicTokenUsage` doesn't carry `thinkingTokens`. Not in any version — not even HEAD. We shim it with an `ObservingChatModel` decorator that estimates from the response content. When the upstream field appears, it's a one-line swap.

The wrong assumption six months ago cost us 3,300 lines and a subprocess management system. The fix is deleting most of it and trusting the library we were already depending on to do the job it was built for.
