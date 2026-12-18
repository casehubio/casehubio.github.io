---
layout: post
title: "When Decorators Can't Listen"
date: 2026-12-18
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [cdi, caching, secrets, decorator, caffeine, quarkus, spring]
---

# When Decorators Can't Listen

Every JQ expression that references `$secret.openai.apiKey` was hitting the backend — Vault, Kubernetes, or SmallRye Config — on every evaluation. For a rule engine evaluating expressions across dozens of rules per case, that is a lot of redundant round-trips. The fix is caching. The interesting part is what CDI wouldn't let us do.

## The decorator pattern for cross-cutting concerns

The platform already uses `@Decorator` for observability. `ObservedAgentBackend` wraps any `AgentBackend` at `@Priority(1900)` and adds Micrometer counters — the backend implementation doesn't know it's being observed. I wanted the same pattern for secret caching and audit: drop `casehub-platform-secrets-cache` on the classpath and every `SecretManager` automatically gets a Caffeine cache and structured access logging. No configuration flag. Module presence is activation.

Two decorators, stacked by priority. Audit at 1800 wraps cache at 1700. The call chain becomes: audit → cache → backend. This means every `secret()` call is logged — including cache hits — which is what a compliance audit trail needs. If audit wrapped inside the cache, you'd only see backend fetches, not access patterns.

![SecretManager decorator chain and three-layer module structure](images/secret-cache-decorator-chain.svg)

## The CDI constraint nobody warned us about

The spec had `@ObservesAsync` on the caching decorator — listen for `SecretChangedEvent`, invalidate the cache entry. Clean design. CDI rejected it at build time:

```
jakarta.enterprise.inject.spi.DefinitionException:
  Decorator declares an async observer method:
  io.casehub.platform.secrets.cache.quarkus.CachedSecretManager
```

CDI decorators cannot have observer methods. The spec says so; Quarkus enforces it. It makes sense on reflection — a decorator's lifecycle is tied to the bean it wraps, not to the event bus. Giving it observer semantics would create ambiguity about when the decorator is active versus when it's observing independently.

The fix was a registry pattern. `SecretCacheRegistry` is a plain `@ApplicationScoped` bean that holds the `CachingSecretManagerCore` reference. The decorator registers itself at construction time:

```java
@Inject
CachedSecretManager(
        @Delegate SecretManager delegate,
        SecretCacheRegistry registry,
        @ConfigProperty(name = "casehub.secrets.cache.ttl-seconds",
                        defaultValue = "300") int ttlSeconds,
        @ConfigProperty(name = "casehub.secrets.cache.max-size",
                        defaultValue = "100") int maxSize) {
    this.caching = new CachingSecretManagerCore(delegate, ttlSeconds, maxSize);
    registry.register(this.caching);
}
```

A separate `SecretCacheInvalidator` bean observes the event and delegates to the registry. The decorator stays focused on wrapping `secret()` calls. The observer stays focused on cache lifecycle. Neither knows about the other's internals.

## Three layers, same as everything else

The module structure follows the established three-layer model. `secrets-cache-core` is pure Java plus Caffeine — framework-neutral, testable in isolation. `secrets-cache` adds the Quarkus CDI decorators. `secrets-cache-spring` wraps any existing `SecretManager` bean via Spring Boot auto-configuration with `@Primary`.

Caffeine was already a dependency in qhorus, eidos, and work — managed by the BOM. Using it here rather than hand-rolling eviction on `ConcurrentHashMap` was a straightforward choice. The secret space is small (tens of entries, not millions), but Caffeine gives us TTL, size-based eviction, and atomic `cache.get(key, loader)` with zero custom threading code.

## What's deferred and why

The issue spec asked for K8s Secret watchers, Vault lease renewal callbacks, and Micrometer metrics. None of those are here. TTL-based expiry at five minutes already solves the actual problem — secrets rotate on the order of hours or days, so a five-minute stale window is a fraction of any rotation period. The `SecretChangedEvent` API exists for when active invalidation matters. Building watchers that maintain persistent connections to K8s or Vault, with reconnection backoff and failure handling, is a different problem with different costs. It can be a separate issue when TTL proves insufficient.

Metrics follow the same reasoning. The observability module already shows how to add Micrometer counters via its own decorator chain. Secret access metrics would be another decorator at another priority — the pattern is established, the work is mechanical, and it doesn't belong in the caching module.
