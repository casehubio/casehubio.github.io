---
layout: post
title: "The Credential Cascade"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [credentials, facade, spi, platform-api]
---

# The Credential Cascade

Platform had four credential mechanisms. None of them talked to each other.

`StaticCredentialStore` holds per-user API keys — Twilio tokens, Shopify secrets, things an operator stores once and connectors look up at runtime. `CredentialResolver` resolves system-level credentials by logical reference name, with the default implementation reading MicroProfile Config. `LlmCredentialStore` holds tenant-scoped LLM vendor keys — what the agent manifest processor writes at startup when it parses `agent-config.yaml`. And `ServiceConnectionProvider` manages user-delegated OAuth tokens with scopes, consent flows, and token refresh.

Each connector picks one directly. API-key connectors inject `StaticCredentialStore`. OAuth connectors inject `ServiceConnectionProvider`. The agent config system uses `LlmCredentialStore` and `CredentialResolver` through its own `AgentManifestCredentialResolver`. Nobody crosses the streams.

This worked until the connectors lifecycle manager arrived. ConnectorLifecycle needs to resolve credentials for any connector without knowing which backend stores them. It shouldn't care whether a credential came from a YAML config file, a tenant-specific store, or an environment variable. It needs one interface.

## The Gap Between the Issue and the Codebase

The original issue proposed cascading `StaticCredentialStore` → `CredentialResolver` → MicroProfile Config. We explored the actual codebase before designing and found the proposal didn't match reality.

![Credential resolution cascade](images/credential-cascade.svg)

`StaticCredentialStore` is actor-scoped — it takes `actorId` as a parameter. It's designed for per-user credentials, not system credentials. `CredentialResolver` is system-scoped and global. `LlmCredentialStore` is tenant-scoped — it was the one missing from the original proposal entirely, despite being the mechanism that actually stores provider API keys at runtime.

The cascade we built: `LlmCredentialStore` first (tenant-scoped explicit config wins), then `CredentialResolver` (system-scoped, which already cascades to Config via `DefaultCredentialResolver`). `StaticCredentialStore` excluded — it's the wrong scope. `ServiceConnectionProvider` excluded — OAuth is a fundamentally different concern.

## Winning Source Only

One design decision worth calling out: when the facade finds a non-empty credential map at any cascade step, it commits to that source entirely. No cross-source merging.

If `LlmCredentialStore` returns `{api-key: "sk-123"}` for a provider, the facade won't also check `CredentialResolver` for a `user` field that might exist there. The winning source is the whole answer. This avoids surprising partial results where half a credential comes from one backend and half from another — a debugging nightmare.

The `source()` method tells callers where a credential came from: `CREDENTIAL_STORE`, `CONFIG`, or `NONE`. Setup wizards and diagnostics can use this to show operators exactly what's configured and where.

## The Split-Package Catch

The code review caught something I'd missed. When we added a `NoOpLlmCredentialStore` to `platform-core` for the Spring default, it shared the same fully-qualified class name as the existing Quarkus `@DefaultBean` version in `platform/`. Both JARs end up on the classpath together — the JVM classloader picks whichever it encounters first, silently ignoring the other.

The fix followed the established pattern: the framework-neutral POJO lives in `platform-core`, and `DefaultBeans.java` in `platform/` has a `@Produces @DefaultBean` that instantiates it. The standalone `@DefaultBean` class was deleted. Every other NoOp in the codebase already works this way — this one was an outlier.

## What This Opens Up

ConnectorLifecycle can now inject `ProviderCredentialFacade` and resolve credentials for any provider without knowing which backend stores them. The `isConfigured()` method gives setup wizards a single call to check whether all required fields are present. And `source()` means diagnostics can tell an operator "your Anthropic key is coming from tenant config" vs "from application.properties" without the operator having to search both places.

The facade is four methods and two cascade steps. The interesting part wasn't the code — it was the gap analysis that reshaped what the cascade actually needed to be.
