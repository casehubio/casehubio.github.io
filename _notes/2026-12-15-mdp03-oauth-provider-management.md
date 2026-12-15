---
layout: post
title: "Teaching the Platform to Manage Its Own OAuth Providers"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [oauth, spi, authn, slack, mock-provider]
---

# Teaching the Platform to Manage Its Own OAuth Providers

OAuth provider credentials in CaseHub were static config properties. You set `casehub.authn.social.google.client-id` in your `application.properties`, and that was it until the next restart. This worked fine for a single deployment with a known set of providers, but it falls apart the moment you want to add a provider at runtime, or test without registering real apps, or handle a provider that doesn't quite follow the standard.

The trigger was Slack. Its v2 OAuth endpoint uses `user_scope` where every other provider uses `scope`, and it nests user tokens inside an `authed_user` object instead of at the response root. We had working workarounds in the examples server, but they were per-app hacks — not platform infrastructure.

## The Slack Fix That Became a Pattern

The tempting fix was a `SlackAuthenticationProvider` subclass, like the existing `GoogleAuthenticationProvider`. But the Slack quirks aren't Slack-specific — they're provider-definition-level config. Any future provider could have the same issues.

Two fields solved it generically. `scopeParameterName` on `OAuthConfig` defaults to `"scope"` and lets any provider override it — Slack's JSON definition sets `"user_scope"`. `TokenMapping` does the same for token response extraction — Slack sets `accessToken` to `"authed_user.access_token"`, and the existing `resolveField` path-walking logic handles the nesting.

```java
public record TokenMapping(
    String accessToken,    // default: "access_token"
    String refreshToken,   // default: "refresh_token"
    ...
) {}
```

The Slack definition now carries its own quirks:

```json
{
  "scopeParameterName": "user_scope",
  "tokenMapping": {
    "accessToken": "authed_user.access_token"
  }
}
```

No Slack-specific Java class. The next provider with similar quirks just sets the right fields in its JSON definition.

## From Static Config to a Proper SPI

![OAuth provider architecture — before and after](images/oauth-provider-architecture.svg)

With the Slack fix landed, the next problem was the config model itself. `ProviderConfigStore` follows the same SPI pattern as `OAuthTokenStore` and `IdentityBindingStore` — interface in `platform-api` (zero dependencies), `@DefaultBean` NoOp in `platform`, real implementations in backend modules.

Three implementations: `InMemoryProviderConfigStore` for tests, `FileProviderConfigStore` for dev (writes to `~/.casehub/oauth-providers.json` with atomic file operations), and `JpaProviderConfigStore` for production. The config-to-store relationship is seed-if-absent — `AuthnConfig.social()` entries bootstrap the store on startup, but the store is authoritative after that. A provider added via admin API doesn't need a config property and doesn't need a restart.

The rebuild mechanism is straightforward. `ProviderConfigChangedEvent` fires when the store is mutated. An observer rebuilds the full provider list and swaps it into the `AuthenticationRouterCore` via a volatile reference. The router itself stays simple — immutable map of providers, replaced atomically.

## Mock Providers for Dev and CI

The third piece was something I'd wanted since the first OAuth integration: a mock provider that completes the flow locally. `MockOAuthAuthenticationProvider` implements `AuthenticationProvider` directly — no HTTP client, no real endpoints. `initiate()` returns a callback URL with a fake code already embedded. `verify()` accepts it and returns a mock identity from the JSON definition.

A definition with `"mock": true` and a `mockIdentity` block is all it takes. The rest of the platform — session manager, token store, connection UI — works unchanged. Playwright tests can now exercise the full Connect-to-Connected flow without registering a real app with Google or Slack.

## What This Opens Up

The admin API for runtime provider management isn't in this branch — just the SPI it'll talk to. With the store in place, that's a REST endpoint and a CDI event fire away. The mock provider opens up end-to-end testing of auth flows in CI, which was previously blocked by the need for real credentials. And the generic `scopeParameterName`/`tokenMapping` approach means adding a new OAuth provider is now just a JSON file — no Java code required unless the provider has truly unique behaviour.
