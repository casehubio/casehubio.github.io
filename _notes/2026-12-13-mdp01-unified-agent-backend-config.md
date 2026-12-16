---
layout: post
title: "One YAML to Rule Them All — Unified Agent Backend Configuration"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [agent, configuration, cdi, quarkus, manifest]
series: issue-1003-unify-agent-backend-config
---

# One YAML to Rule Them All — Unified Agent Backend Configuration

There was a configuration split that had been bothering me for a while. If you wanted to deploy an Anthropic backend in CaseHub, you had to wire it in two places: `agent-config.yaml` for the vendor declaration, and `application.properties` for the actual model and timeout settings. The manifest knew which provider you wanted; the properties file knew how to talk to it. Neither knew the whole picture.

This was not a bug — it was an evolutionary seam. The manifest system was added after the CDI backend modules were written. The ServiceLoader path always unified them: `BackendProvider.create(properties)` reads everything from the manifest. The CDI path never caught up.

Today it did.

## The Pattern Was Already There

`OllamaBeans` had already solved this. It injects `Instance<AgentManifestResult>`, pulls the provider's property map by vendor key, and uses `mp.getOrDefault("property-key", config.property())` for every configurable field. The config interface becomes a fallback, not the source of truth. The manifest value wins when present; nothing breaks when it is absent.

The gap was that `ClaudeBeans`, `OpenAiBeans`, and `GeminiBeans` did not follow that pattern. They read exclusively from their `@ConfigMapping` interfaces.

![Configuration resolution before and after](images/2026-12-13-unified-agent-backend-config-flow.svg)

The fix was mechanical. Each class gained two package-private static helpers:

```java
static Map<String, String> manifestProps(Instance<AgentManifestResult> manifest, String vendor) {
    return manifest.isResolvable()
            ? manifest.get().providers().getOrDefault(vendor, Map.of())
            : Map.of();
}

static AnthropicChatModelProperties resolveAnthropicProperties(Map<String, String> mp,
                                                               AnthropicChatModelConfig config) {
    return new AnthropicChatModelProperties() {
        public String defaultModel() { return mp.getOrDefault("default-model", config.defaultModel()); }
        public Duration defaultTimeout() {
            String val = mp.get("default-timeout");
            return val != null ? Duration.parse(val) : config.defaultTimeout();
        }
        // ...
    };
}
```

The `resolve*Properties` helper is package-private for testability — tests can call it directly with known map values without CDI wiring.

## Vendor Keys

One decision worth recording: `ClaudeBeans` has two independent backends, and they needed different vendor keys.

| Backend | Vendor key | Config prefix |
|---------|-----------|---------------|
| `ClaudeAgentClient` (subprocess CLI) | `claude` | `casehub.platform.agent.claude` |
| `AnthropicNativeChatModel` (HTTP API) | `anthropic` | `casehub.platform.agent.anthropic` |
| `OpenAiAgentBackend` / chat model | `openai` | `casehub.platform.agent.openai` |
| `GeminiAgentBackend` / chat model | `gemini` | `casehub.platform.agent.gemini` |

The vendor key mirrors the `@ConfigMapping` prefix — they serve the same conceptual role in different layers. If you're configuring the Anthropic HTTP backend, you write `vendor: anthropic` in the manifest; if you're configuring the Claude CLI, you write `vendor: claude`. They coexist independently.

## What Changed for Users

If you've been setting `casehub.platform.agent.anthropic.default-model` in `application.properties`, nothing breaks. The config becomes the fallback, not the source. You can keep it.

If you want to consolidate, you can now express the full backend configuration in `agent-config.yaml`:

```yaml
providers:
  - vendor: anthropic
    credential: env:ANTHROPIC_API_KEY
    default-model: claude-sonnet-4-20250514
    default-timeout: PT3M
    max-tokens: 16384
    cache-policy: SYSTEM_AND_TOOLS
```

The credential resolution, model selection, timeout, and cache behaviour all come from one place.

## The Invariants That Didn't Change

Credentials still go through `AgentManifestProcessor` → `LlmCredentialStore`. The `*Beans` classes still read `apiKey()` from the `@ConfigMapping` — the resolution pipeline for authenticated API sessions is upstream of the beans layer, and unifying it would be a larger change.

The `AgentConcurrencyGate` override also held: if the gate is active, `maxConcurrentSessions()` returns 0 regardless of what the manifest says. The manifest can suggest a concurrency limit; the gate can override it. That precedence is correct.

## Embedding Models — A Second Key

The embedding model backends were the last holdout. `openAiEmbeddingModelBackend` hardcoded `text-embedding-3-small`; `geminiEmbeddingModelBackend` hardcoded `text-embedding-004`. Neither consulted the manifest.

The fix followed the same `manifestProps` + `resolveEmbeddingModel` pattern. One decision worth recording: the manifest key is `default-embedding-model`, not `default-model`. OpenAI and Gemini use fundamentally different models for chat and embedding — `gpt-4.1` and `text-embedding-3-small` are not interchangeable. Ollama gets away with `default-model` for both because the same model often serves both roles there.

| Backend | Vendor key | Chat model key | Embedding model key |
|---------|-----------|----------------|---------------------|
| Claude CLI | `claude` | `default-model` | — |
| Anthropic HTTP | `anthropic` | `default-model` | — |
| OpenAI | `openai` | `default-model` | `default-embedding-model` |
| Gemini | `gemini` | `default-model` | `default-embedding-model` |
| Ollama | `ollama` | `default-model` | `default-model` |

The full configuration surface is now manifest-driven across all providers.

## 31 Tests, Zero CDI Required

Each new `resolve*Properties()` helper can be tested with a plain map and a config stub — no Quarkus, no CDI wiring, no `@QuarkusTest` overhead. The tests are fast and readable: pass a map with the override value, verify it wins; pass an empty map, verify the config default wins; activate the gate, verify concurrency returns zero.

That testability was not an accident. Making the resolution logic extractable forced the implementation into a shape where the manifest-first behaviour is explicit and isolated rather than buried inside producer methods.
