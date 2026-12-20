---
layout: post
title: "Threading a Connection Name Through Three Layers"
date: 2026-12-20
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [oauth, auth, credential-management, platform-integration]
---

# Threading a Connection Name Through Three Layers

The credential management UI already supports 1..N OAuth connections per provider visually — provider-status-row renders "+ OAuth" and credential-row renders each credential independently. But the platform wiring underneath was still single-connection. One Google account per user. The API surface for named connections had landed in platform#1176: `name` and `isDefault` on `ServiceConnection` and `OAuthTokenRecord`, plus `findByName`, `findAllForProvider`, `deleteByName`, and `setDefault` on the token store. This session threaded that API end-to-end.

## The Abstraction Leak Worth Taking

The design question that mattered was how the connection name reaches the token store. The OAuth flow stores tokens deep inside `AbstractOAuthAuthenticationProvider.verify()` — a method whose job is authentication, not connection management. The clean design would separate token storage from authentication verification, letting the caller store with whatever name they choose. That's a significant refactor of a core platform class for one new field.

The pragmatic path: pass `connectionName` through the `data` map that already flows through `verify()`. The map is a bag of provider-specific keys — `code` for OAuth, credential assertions for WebAuthn. Adding `connectionName` to it is a minor abstraction leak: a storage concern riding in an authentication data structure. But it's backward-compatible (absent key defaults to `"default"`), and the alternative was refactoring the inheritance hierarchy of every OAuth provider implementation.

```java
String connName = data.containsKey("connectionName")
    ? String.valueOf(data.get("connectionName")) : "default";
boolean isDefault = "default".equals(connName);
```

The `isDefault` rule is deliberately simple: `name.equals("default")` → true, anything else → false. No querying the store to check whether other connections exist. Users can change the default later via `setDefault()`.

## A Bug That Was Already There

The platform's `ServiceConnectionProviderCore.listConnections()` had a bug that only surfaces with multiple connections: it iterates all token records but calls `getConnection(actorId, provider, tenancyId)` — the un-named variant — for each one. Two Google connections produce two copies of the default. The fix builds `ServiceConnection` directly from the `OAuthTokenRecord` already in hand, computing missing scopes inline rather than re-querying each record by name.

## The Name Prompt Decision

When should the UI ask for a connection name? Three options: auto-name ("Google (2)"), always prompt, or prompt only when needed. We went with the third — the name input appears only when the user clicks "+ OAuth" for a provider that already has a credential. First connection goes straight to the OAuth flow with no prompt; it stores as `"default"` and the UI renders the provider display name instead.

![Named OAuth connection flow — name travels from UI prompt through callback body, data map, and into the token store](images/named-oauth-flow.svg)

The rendering side is straightforward: credential-row checks `conn.name === 'default'` and substitutes the provider's display name. User-given names render as-is. Every action event (disconnect, delete, consent) now carries `connectionName` so the controller knows which specific connection to operate on.

This is pure plumbing — no new concepts, no new components. But it touches every layer: platform token storage, platform connection listing, backend REST endpoints, TypeScript types, the auth controller, and both UI components. The kind of change where the design is simple and the work is making sure every seam carries the new field through.
