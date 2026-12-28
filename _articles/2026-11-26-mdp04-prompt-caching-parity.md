---
layout: post
title: "Prompt Caching Is Not a Feature — It's Three Different Features"
date: 2026-11-26
entry_type: article
subtype: diary
projects: [casehubio/platform]
tags: [agent-service, caching, anthropic, openai, gemini, sdk, llm]
series: issue-998-prompt-caching-parity
---

# Prompt Caching Is Not a Feature — It's Three Different Features

Every LLM vendor offers "prompt caching." The term suggests a common concept — cache the parts of your prompt that don't change between requests and pay less for them. But beneath the surface, the three major vendors have designed fundamentally different mechanisms, with different levels of control, different semantics, and different trade-offs. If you're wrapping these SDKs in a platform abstraction, treating them as one feature is a mistake.

## What each vendor actually means by caching

**Anthropic** gives you explicit, per-block control. You mark individual content blocks — system messages, tool definitions, conversation prefixes — with a `cache_control` annotation. The server caches whatever you mark and serves it from cache on subsequent requests. The control is surgical: you decide exactly what gets cached and what doesn't.

```java
var builder = TextBlockParam.builder().text(systemPrompt);
if (cachePolicy != CachePolicy.NONE) {
    builder.cacheControl(CacheControlEphemeral.builder().build());
}
```

**OpenAI** takes the opposite approach: prompt caching is completely automatic. Any prompt longer than 1024 tokens gets cached. There's no client-side toggle, no annotation, no opt-in. What OpenAI does expose is `store` — which sounds like caching but is actually stored completions for fine-tuning distillation and evals. Entirely different feature, entirely different purpose.

**Gemini** requires lifecycle management. You create a `CachedContent` resource with an explicit TTL, containing your system instructions, tools, and conversation prefix. You get back a resource name, and you pass that name to subsequent requests. The cache is an object you manage — it has creation, update, and deletion semantics.

Three vendors. Three architectures. One word.

## Why this matters for platform design

The casehub platform calls vendor SDKs directly — not through LangChain4j's `ChatModel` abstraction for the streaming paths. That means we can expose the full capability of each SDK. But it also means we need a coherent abstraction layer that doesn't force one vendor's model onto the others.

The design splits into two tiers. The common tier is a `CachePolicy` enum — `NONE`, `SYSTEM_AND_TOOLS`, `ALL_STATIC` — that expresses caching intent without coupling to any vendor's mechanism. Each backend interprets the policy using its own SDK:

```java
public enum CachePolicy {
    NONE,
    SYSTEM_AND_TOOLS,
    ALL_STATIC
}
```

Anthropic maps `SYSTEM_AND_TOOLS` to `CacheControlEphemeral` on system message blocks and the last tool definition. OpenAI ignores it — caching is automatic. Gemini would use it to decide whether to create a cached content resource (a future step, since the lifecycle management isn't trivial).

The vendor-specific tier puts features with no cross-vendor equivalent on the properties interfaces where they belong. OpenAI's `store` boolean for stored completions. Gemini's `cachedContent` string for pre-created cache resource names. These aren't caching abstractions — they're distinct vendor features that happen to live near caching in the API surface.

## The bug we found

There was a concrete bug driving this. The Anthropic mapper hardcoded `CacheControlEphemeral` on the last tool definition regardless of the `cacheAutomatically` flag:

```java
// Before: always applies cache_control, ignoring the flag
if (i == tools.size() - 1) {
    builder.cacheControl(CacheControlEphemeral.builder().build());
}
```

If you explicitly disabled caching via `cacheAutomatically = false`, system message caching would stop but tool caching would carry on. The fix gates both by the same `CachePolicy`:

```java
// After: respects the policy
if (cacheTools && i == tools.size() - 1) {
    builder.cacheControl(CacheControlEphemeral.builder().build());
}
```

## Dead code, honestly named

OpenAI's `promptCacheRetention` property had been declared, wired through every config layer — Quarkus `@ConfigMapping`, Spring `@ConfigurationProperties`, ServiceLoader provider — and never consumed. The streaming backend's `buildEventStream()` method never read it. A previous code review caught why: the property was mapped to `store(true)` in the OpenAI SDK, which enables stored completions for fine-tuning, not prompt caching. Prompt caching on OpenAI is automatic. The property was quietly left unwired.

We removed it and replaced it with what it should have been: a `store` boolean that honestly describes what it does. Default `false`. When enabled, it sets `store(true)` on the request builder. The name matches the SDK parameter. The docs can describe what stored completions actually are without having to explain why `promptCacheRetention` doesn't cache prompts.

## Configuration surfaces

The `CachePolicy` enum is now configurable at every layer:

```properties
# Quarkus
casehub.platform.agent.anthropic.cache-policy=SYSTEM_AND_TOOLS

# Spring Boot
casehub.platform.agent.anthropic.cache-policy=NONE
```

Backward compatibility is preserved. The existing `cacheAutomatically()` default method on `AnthropicChatModelProperties` now derives from `cachePolicy()`:

```java
default CachePolicy cachePolicy() {
    return cacheAutomatically() ? CachePolicy.SYSTEM_AND_TOOLS : CachePolicy.NONE;
}
```

Existing code that overrides `cacheAutomatically()` continues to work — `cachePolicy()` picks it up. New code can override `cachePolicy()` directly for the finer-grained `ALL_STATIC` option.

## What's not here yet

Per-message `cache_control` on arbitrary conversation messages — the Anthropic SDK supports it, but it requires metadata on LangChain4j `ChatMessage` objects that the current API doesn't carry. That's a LangChain4j integration concern, not a platform one.

Gemini cache lifecycle management — creating, updating, and deleting cached content resources. The SDK supports it (`Client.caches.create()`), but automated cache management has its own complexity: TTL tracking, resource cleanup, and the question of who owns the cache lifecycle. For now, the platform accepts a pre-created resource name via `cachedContent` and passes it through. Users who create cached content externally can reference it; automated management is a separate piece of work.

The `CachePolicy` on `AgentSessionConfig` is forward-looking — streaming backends currently read caching config from properties, not per-request. But the field is there for when a caller needs to override the default for a specific invocation.
