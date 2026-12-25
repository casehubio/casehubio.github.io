---
layout: post
title: "Seven Types and a Bug That Would Have Bitten Us"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [langchain4j, agent-infrastructure, chatmodel, implementation, architecture]
series: issue-1205-langchain4j-alignment
---

# Seven Types and a Bug That Would Have Bitten Us

The [previous entry](2026-12-23-mdp01-the-assumption-that-cost-us-three-thousand-lines.md) ended with the investigation complete and a plan on the table: replace CaseHub's per-vendor agent backends with LangChain4j's `ChatModel` as the model layer. This is the implementation.

## The new model layer

Four types form the foundation. `CasehubTokenUsage` extends LangChain4j's `TokenUsage` with two fields the upstream doesn't have yet: `thinkingTokens` (how many tokens the model spent on extended thinking) and `apiDurationMs` (wall-clock time for the API call). It overrides `add()` so that when you aggregate token usage across multiple calls — which the session pool does constantly — the extra fields survive instead of being silently dropped.

`ObservingChatModel` wraps any `ChatModel` and does the enrichment: it times the delegate call and replaces the response's `TokenUsage` with a `CasehubTokenUsage`. One detail that mattered: LangChain4j's `ChatResponse` stores metadata (response ID, model name, finish reason, token usage) in a `ChatResponseMetadata` object. The original plan rebuilt the response from scratch, which would have lost the ID and model name. We used `response.metadata().toBuilder().tokenUsage(enriched).build()` instead — preserves everything, replaces one field.

`ChatMemorySession` implements `AgentSession` using a `ChatModel` and an in-memory message list. System prompt goes in first, then user messages and AI responses accumulate turn by turn. `clear()` resets to the system prompt. No subprocess, no IPC, no process lifecycle — just a list and a `chat()` call.

`VendorChatModelFactory` maps a vendor name and a property bag to a configured `ChatModel`. Two vendors: Anthropic (direct API) and Vertex AI Anthropic. I dropped OpenAI and Ollama from the plan — nobody in the platform uses them, and adding a switch case later is trivial. The plan called for four; two is what we need.

![Before and after: per-vendor backends replaced by ChatModel layer](images/2026-12-23-chatmodel-layer.svg)

## The refactoring

`RoutingChatModel` held a `Map<String, ChatModelBackend>` where `ChatModelBackend` was a wrapper pairing a string key with a `ChatModel`. That indirection existed because the original design anticipated backends that were more than just a ChatModel — but none ever were. The constructor now takes `Map<String, ChatModel>` directly. The `ChatModelBackend` interface still exists for CDI discovery while the transition runs, but it's dead weight.

`SessionPool` took an `AgentBackend` to create sessions. Now it takes a `Function<AgentSessionInit, AgentSession>` — a session factory. The pool doesn't care how sessions are made; it cares about checkout, release, pre-warming, and eviction. Callers pass `backend::openSession` or a lambda that creates `ChatMemorySession` instances.

`StructuredAgentInvoker` — the workhorse that most of agency-core uses to call an LLM and parse the JSON response — got new methods that take `ChatModel` directly. The old `AgentProvider`-based methods stay as deprecated bridges. Twenty-nine production files across agency were migrated to the new API.

## The bug

The code review caught something I'd have missed. `ChatMemorySession.query()` added the `UserMessage` to the message list *before* calling `model.chat()`. If the model call throws — timeout, rate limit, network error — the user message is in the list with no corresponding AI response. The next query sends a conversation with two consecutive user messages. Most LLM APIs reject that.

The fix: build the request from a copy of the messages list. Only mutate the real list after both the model call and the AI message are in hand. Three lines of difference; a nasty production bug avoided.

## What we didn't do

The `AgentProvider` interface can't be deleted yet. It's not just an API surface — it's a decorator chain. `GatedAgentProvider` wraps it for admission control. `OutputGuardrailDecorator` and `InputGuardrailDecorator` wrap it for content filtering. `ReflexAgentProvider` wraps it for intent routing. These decorators carry real production logic, and they bundle two concerns: stateless single-turn invocation and stateful session creation. Separating those is an architectural question, not a find-and-replace.

The per-vendor modules (~3,300 lines) can't be deleted until the decorator chain is redesigned. They compile, they work, they're just not needed for anything the new types don't already handle. They'll go when the decorator question is answered.

The timeout question is also open. `AgentSessionConfig` carried a timeout; `ChatModel.chat()` is a blocking call with no timeout parameter. We deferred this — it needs a decision about whether timeouts live in the vendor factory (centralised) or at each call site (per-invocation). Both have trade-offs.
