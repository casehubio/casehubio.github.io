---
layout: post
title: "Two Thousand Lines and a Streaming Model"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [chatmodel, agentprovider, migration, streaming, langchain4j]
series: issue-1205-langchain4j-alignment
---

# Two Thousand Lines and a Streaming Model

Continuing from [The Chain That Decorated Itself](2026-12-25-mdp02-the-chain-that-decorated-itself.md), where we built the ChatModel decorator chain. This entry covers the other half: migrating every remaining consumer, deleting the old infrastructure, and adding real-time streaming for speech.

## The Last Twelve Files

With the decorator chain wired — InputGuardrail → Reflex → OutputGuardrail → Gate → Timeout → Observing → Routing — the remaining work was migrating the consumers that still injected `AgentProvider`.

Twelve production files across six modules. The pattern was the same in each: replace `AgentProvider` with `ChatModel`, build a `ChatRequest` from system/user prompts, call `chatModel.chat()`, extract text from the response. `AgentHttpService`, `CompositionBeans`, `AgentInvokeHandler`, `AgentCorpus` — all straightforward.

The interesting one was `AgentServiceBeans` and its annotation processor. `AgentServiceProcessor` generates proxy classes at compile time — it hardcodes the constructor signature and method bodies in `PrintWriter.println()` calls. Every `agentProvider.invokeBlocking(config, timeout)` in the generated code became a `chatModel.chat(request)`. Structured output handling changed too: instead of passing a JSON schema through `ResponseFormat` on the config object, the generated code now includes the schema instruction directly in the system prompt.

![Before and after: CDI decorator chain replaced by plain ChatModel wrapping](images/2026-12-25-chatmodel-before-after.svg)

## The Deletion

Once all consumers were on `ChatModel`, the old types had no production references. We deleted:

- **8 CDI decorators and wrappers** — `GatedAgentProvider`, `InputGuardrailDecorator`, `OutputGuardrailDecorator`, `ReflexAgentProvider`, their Spring counterparts, and both `BeanPostProcessor` classes
- **3 session types** — `GatedAgentSession`, `ReflexAgentSession`, and the session leak tracking that only made sense with long-lived `AgentProvider.openSession()` sessions
- **`RoutingAgentProvider`** and its producer in `RouterBeans`
- **6 per-vendor backend types** — `ClaudeAgentProvider`, `ClaudeAgentClient`, `ClaudeAgentSession`, and the properties/mapper/factory classes that existed solely to bridge the native Anthropic SDK to the old `AgentBackend` interface
- **`NoOpAgentProvider`** and `AgentProviderQN`

2,042 lines removed. The `AgentProvider` and `AgentBackend` interfaces themselves still exist — they have javadoc references and `AgentSessionConfig` (the HTTP API DTO) depends on the type. Dead code, but deleting them touches the HTTP contract. That's a separate, smaller task.

## Streaming Where It Matters

The speech modules had been migrated from streaming `AgentProvider.invoke()` to synchronous `ChatModel.chat()` in an earlier session. That worked but introduced a latency regression — the client waited for the full LLM response before receiving any text. For real-time speech, that's the difference between conversational and awkward.

LangChain4j provides `StreamingChatModel` with an `onPartialResponse` callback that fires per token. We added a `StreamingChatModel` CDI producer in `ClaudeBeans` using `AnthropicStreamingChatModel`, then rewrote `SpeechWebSocket`'s streaming generator to accumulate tokens in a buffer, detect sentence boundaries as they arrive, and fire TTS synthesis the moment a sentence completes. The synchronous `ChatModel` path stays as a fallback when no streaming model is configured.

The sentence detection is simple — period, exclamation, or question mark followed by whitespace — but it's effective. The first sentence reaches TTS while the model is still generating the third. That's what makes the difference between a voice assistant that feels responsive and one that feels like it's thinking.

## One More

`DemoAvatarAgentProvider` in the life repo was the last `AgentProvider` implementation outside platform. A demo-profile stub with canned responses — replaced it with `DemoAvatarChatModel` implementing `ChatModel` directly. Git detected it as a rename with 63% similarity, which feels about right.

Three items closed. The `AgentProvider` interface is still technically present but it's a corpse — no production code implements it, no CDI bean produces it, no consumer injects it. The next session that touches this area will find only `ChatModel` in the chain.
