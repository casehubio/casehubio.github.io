---
layout: post
title: "The Layer That Wasn't Earning Its Keep"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [langchain4j, chatmodel, migration, architecture]
series: issue-1205-langchain4j-alignment
---

# The Layer That Wasn't Earning Its Keep

Six months ago we built custom vendor backends for every LLM provider because
LangChain4j's Anthropic client didn't support caching. That turned out to be
wrong — LangChain4j places cache markers which clients use if they have the
option enabled. The custom backends were solving a problem that didn't exist.

The first two sessions of this migration built the foundation: `ChatModel`
wrappers (`ObservingChatModel`, `ChatMemorySession`, `VendorChatModelFactory`),
refactored `RoutingChatModel` and `SessionPool` to work with `ChatModel`
directly, and migrated the core agency types that `StructuredAgentInvoker`
callers depend on. This session was about the second half — the callers
themselves.

## What the before/after looks like

![ChatModel migration before and after](images/2026-12-23-chatmodel-migration-before-after.svg)

The old path: caller → `AgentProvider` → `invoke()` returns a Mutiny `Multi<AgentEvent>` →
stream `TextDelta` events → collect into a string → pass to `StructuredAgentInvoker`'s
deprecated bridge method. The new path: caller → `ChatModel` → `chat(ChatRequest)` →
get the text from `ChatResponse`. One method call, synchronous, no event stream
reassembly.

The interesting part isn't the type rename — it's what disappears. `AgentSessionConfig`
is gone from every call site. `AgentEvent.TextDelta` filtering is gone. The
`Multi.subscribe().asStream().forEach()` ceremony is gone. What's left is a
function call that takes a request and returns a response.

## The callers that mattered

The migration touched four distinct layers in agency:

**Stigmergy** — `LlmSummarisers` and `InterpretationBuilder` both constructed
`AgentSessionConfig.of(systemPrompt, userPrompt)` and called the deprecated
`StructuredAgentInvoker.invoke(provider, config, ResponseType.class)`. Each
one became `invoke(chatModel, systemPrompt, userPrompt, ResponseType.class)`.
Three factory methods in `LlmSummarisers`, each with the same pattern.

**Agentic YAML compilers** — seven files. `PatternCompiler` passed `AgentProvider`
to `SwarmRoutingStrategy`, which had already been migrated to take `ChatModel`.
Same for `HiveTopologyCompiler` → `HivePatternAdapter`, and
`DistributedTopologyCompiler` → `DistributedTopologyBuilder`. These were
type-mismatch compilation errors — the leaf types had moved to `ChatModel` in
the previous session, but their callers hadn't followed.

**CDI and Spring wiring** — `EngineAdapterBeans` injected `Instance<AgentProvider>`
and distributed it to three producer methods. `AgencyAutoConfiguration` had four
bean methods taking `AgentProvider`. All changed to `ChatModel`. The Spring
integration test needed a `ChatModel` mock bean added alongside the existing
`AgentProvider` mock.

**Speech endpoints** — the most substantive change. `SpeechWebSocket` used
`AgentProvider.invoke()` with Mutiny streaming to deliver text sentence by
sentence as tokens arrived from the LLM. The streaming generator called
`onSentence.accept()` progressively, so TTS could start speaking while the
LLM was still generating. With `ChatModel.chat()`, the full response arrives
synchronously before sentence splitting begins. First-sentence latency goes
up. This is a known tradeoff — `StreamingChatModel` exists in LangChain4j for
exactly this case, but wiring it in is a separate piece of work.

## The test migration tail

The production changes were 15 files. The test migration was roughly 40 — and
that's where the volume lived. Every test that mocked `AgentProvider` or
constructed one inline needed to change to mock `ChatModel`. The wrinkle:
`ChatModel` is not a `@FunctionalInterface`, so test helpers like
`returning(String response)` that used lambda syntax (`request -> ChatResponse.builder()...`)
don't compile. Each one became a Mockito mock with `when(model.chat(any())).thenReturn(...)`.

Mechanically straightforward but tedious enough that Claude handled the bulk of
it in parallel forks while I worked on the engine-adapter tests, which needed
deeper changes — `LlmJudgmentPhaseTest` had been mocking `AgentProvider.invoke()`
with Mutiny `Multi.createFrom().items(TextDelta, InvocationComplete)` to simulate
streaming responses. Those became simple `ChatResponse.builder().aiMessage(text).build()` stubs.

## What's still on `AgentProvider`

The deprecated bridge methods in `StructuredAgentInvoker` stay until the cross-repo
migration completes — other repos still call through them. The platform's
`AgentProvider` decorator chain (gating, guardrails, composition) is a separate
redesign tracked under its own issue. And `TopologyContext` still has callers in
test code that construct it with mock `AgentProvider` instances — those compile
because the record field changed, but the broader test corpus has deprecated-API
usage that will migrate incrementally.

The agency repo builds clean. Cross-repo migration is next — mechanical, mostly
transitive through `agency-core`, one repo at a time.
