---
layout: post
title: "The Timeout That Wasn't"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [chatmodel, timeout, langchain4j, decorator, virtual-threads]
series: issue-1205-langchain4j-alignment
---

# The Timeout That Wasn't

Continuing the LangChain4j alignment from [the previous entry](2026-12-23-mdp03-eleven-repos-one-type-change.md).

The migration from AgentProvider to ChatModel removed two explicit timeouts from the invocation path: `AgentText.TIMEOUT` (120 seconds) in engine-adapter-core, and `LlmAgentBase.INVOCATION_TIMEOUT` (3 minutes) in devtown. Neither was carried forward to the new `ChatModel.chat()` API. The Anthropic SDK's default timeout is 10 minutes. So every LLM call across 11 repos was now protected by... nothing useful. A hung model call would block a thread for 10 minutes before anyone noticed.

I considered three options: configure timeouts in the vendor SDK builders, enforce them in a decorator, or both. The vendor-native approach is cleaner for Anthropic — `AnthropicChatModel.Builder.timeout(Duration)` sets a real HTTP deadline. But LangChain4j's Vertex module has no timeout parameter at all. That gap meant vendor-native alone would leave Vertex unprotected, and mixing enforcement mechanisms across vendors adds complexity for no gain.

A decorator was the uniform answer. `TimeoutChatModel` wraps any `ChatModel`, submits the delegate call to a virtual-thread executor, and waits with `Future.get(timeout, unit)`. Every call, every vendor, same mechanism.

![ChatModel decorator chain](images/timeout-decorator-chain.svg)

The decorator order matters. `TimeoutChatModel` wraps outermost, so `ObservingChatModel` (which records API duration and enriches token usage) only measures the actual call time — not the timeout ceiling. A timed-out call never reaches the observation layer, which means no partial metrics get emitted.

For configuration, I wanted app developers to control their own timeout without touching platform wiring. The obvious CDI approach — a `@ChatTimeout("PT30S")` annotation on the injection point, with the producer reading `InjectionPoint` metadata — doesn't work. The ChatModel producer is `@ApplicationScoped`, and CDI only exposes `InjectionPoint` for `@Dependent`-scoped beans. So the platform producer wraps every ChatModel with the config default (PT2M), and components that need something different construct `new TimeoutChatModel(chatModel, Duration.parse("PT5M"))` directly. The annotation exists in `platform-api` as documentation and a marker for explicit wiring — not dead code, but not auto-wired either.

The config key is `casehub.platform.agent.chat-timeout`, vendor-neutral. The old `casehub.platform.agent.anthropic.default-timeout` was removed along with the entire `defaultTimeout` field from `AnthropicNativeChatModel` — that field was stored but never actually passed to the HTTP client. Dead from the start.

Claude caught a real bug in the review. The original `TimeoutChatModel.chat()` used try-with-resources on the executor:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    return executor.submit(() -> delegate.chat(request))
            .get(timeout.toMillis(), TimeUnit.MILLISECONDS);
}
```

When the timeout fires, the catch block prepares the RuntimeException — but then `close()` runs during stack unwinding. `ExecutorService.close()` calls `awaitTermination()`, which blocks until the still-running virtual thread completes. If the HTTP call is genuinely hung (the exact scenario we're protecting against), `close()` blocks indefinitely. The timeout provides no actual time bound. The fix: capture the `Future` and call `cancel(true)` before `close()` runs. The cancellation interrupts the virtual thread, which causes OkHttp to close the socket, and `close()` returns promptly.

The second issue was simpler. `RoutingChatModel` and `AnthropicNativeChatModel` both already read `ChatRequest.parameters().modelName()` and use it for routing and API calls. Three consumers — AML, clinical, and engine — had model fields that were resolved and stored but never passed through to the `ChatRequest`. Adding `.modelName(resolvedModel)` to each consumer's `ChatRequest.builder()` call was the entire fix. The infrastructure was there all along; nobody had wired it up during the migration.

