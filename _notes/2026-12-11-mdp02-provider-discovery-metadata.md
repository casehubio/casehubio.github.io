---
layout: post
title: "Making Provider Discovery Worth Calling"
date: 2026-12-11
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [authn, spi, provider-discovery, platform-api]
---

# Making Provider Discovery Worth Calling

The connections endpoint had a `listProviders()` method that returned `Set<String>` — bare IDs like `"google"`, `"github"`, `"apple"`. A UI calling this endpoint knew *which* providers existed but nothing about *what* they were. Display names, authentication types, default scopes — all hardcoded client-side. Add a custom provider or restrict the available set, and the UI breaks.

The fix needed to answer a specific question: where does provider metadata actually live?

## The metadata was already there — just implicit

Each concrete `AuthenticationProvider` already knows its method name, its default scopes, and implicitly whether it's OAuth or WebAuthn. `GoogleAuthenticationProvider` has `METHOD = "google"` and `DEFAULT_SCOPES = Set.of("openid", "email", "profile")`. The information exists; it's just not surfaced through the SPI.

The alternative was a parallel `ProviderRegistry` — a standalone registry that both OAuth and WebAuthn providers register into at startup. More flexible in theory, but it creates a second source of truth for "what providers exist." The `AuthenticationRouter` already holds the complete list. Adding a `descriptor()` method to `AuthenticationProvider` makes implicit metadata explicit without introducing a parallel path.

![Before and after: ConnectionEndpointCore switches from ScopeRegistry to AuthenticationRouter](images/provider-discovery-before-after.svg)

## Two new types, one wiring change

`AuthenticationMethodType` is a three-value enum: `OAUTH`, `WEBAUTHN`, `PASSWORD`. `AuthenticationProviderDescriptor` is a record carrying `providerId`, `displayName`, `type`, and `defaultScopes`. Both live in `platform-api` — zero dependencies, pure Java.

```java
public record AuthenticationProviderDescriptor(
        String providerId,
        String displayName,
        AuthenticationMethodType type,
        Set<String> defaultScopes) {

    public AuthenticationProviderDescriptor {
        defaultScopes = defaultScopes != null ? Set.copyOf(defaultScopes) : Set.of();
    }
}
```

The compact constructor follows the codebase convention — every record holding a `Set<String>` applies `Set.copyOf()`. The code review caught this missing on the first pass.

`AuthenticationProvider` gains a `descriptor()` default method that returns `OAUTH` with an empty scope set — backward-compatible for any implementations outside this repo. Each concrete provider overrides it with its actual metadata. `AuthenticationRouter` gains `providerDescriptors()`, and `AuthenticationRouterCore` implements it by collecting `descriptor()` from each registered provider.

The interesting wiring change: `ConnectionEndpointCore` previously depended on `ScopeRegistry` just for the provider list. The scope registry is demand-driven — providers appear only when consumer beans declare `@RequiresScopes`. That's the wrong abstraction for "what providers are available." The router already owns that answer. Swapping the dependency means the endpoint now talks to the natural owner of provider enumeration, and `ScopeRegistry` stays focused on scope management where it belongs.

## The password provider gap

The code review surfaced a gap worth noting. `PasswordAuthenticationProviderCore` in `registration-core` implements `AuthenticationProvider` but had no `descriptor()` override. It fell back to the default — which returns `OAUTH` as the type. A password provider appearing as OAuth in the discovery response would be wrong in a way that's hard to catch downstream. The `PASSWORD` enum value existed specifically for this, unused until the review caught it.

The REST response now looks like what a UI controller actually needs:

```json
[
  {"providerId": "google", "displayName": "Google",
   "type": "OAUTH", "defaultScopes": ["openid", "email", "profile"]},
  {"providerId": "webauthn", "displayName": "Passkey",
   "type": "WEBAUTHN", "defaultScopes": []},
  {"providerId": "password", "displayName": "Password",
   "type": "PASSWORD", "defaultScopes": []}
]
```

The `pages-auth` UI controller can now auto-populate login pages and connection management screens from this response — which providers to show, what type of flow each uses, and what scopes to request. Brand visuals (icons, colours) stay client-side where they belong; the server provides capability metadata.
