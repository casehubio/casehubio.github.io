---
layout: post
title: "Pluggable identity enrichment and three OAuth papercuts"
date: 2026-12-12
entry_type: note
subtype: diary
projects:
  - casehubio/platform
tags: [identity, oauth, spi, apple, platform-api]
---

# Pluggable identity enrichment and three OAuth papercuts

The identity endpoint returns everything it can assemble about the current user — actor ID, tenancy, groups, connected providers, passkey count, credential count. But it couldn't return a display name or email address. Those live in `UserStore`, which belongs to the registration module. The identity endpoint lives in `authn-core`, which has no dependency on registration and shouldn't.

The fix is the same SPI pattern used everywhere else in the platform: a `UserProfileSource` interface in `platform-api` with a no-op default that returns empty, and a real implementation in `registration-core` that delegates to `UserStore.findById()`. When the registration module is on the classpath, the `@Alternative @Priority(200)` displaces the no-op. When it's absent, the identity endpoint still works — it just returns null for displayName and email.

![UserProfile enrichment via UserProfileSource SPI](images/2026-12-12-identity-enrichment-spi.svg)

The interesting constraint is error isolation. Every enrichment call in `IdentityEndpointCore` is wrapped in a try/catch that returns a safe default on failure. If the WebAuthn store throws, passkey count is zero. If the profile source throws, displayName and email are null. The endpoint never fails because an optional module is misbehaving. `safeProfileData()` follows the same pattern — `Optional.empty()` on exception, then `map()` to extract the fields into the `UserProfile` record.

The OAuth fixes that followed were all consequences of the config-driven provider refactor from the previous session. Three things broke quietly.

**Apple lost token refresh.** The refactor moved refresh config construction into two loops: one over classpath-discovered providers, one over config-only providers. Apple has no classpath descriptor (it needs special handling for JWT client secrets), and its config doesn't include an explicit `tokenEndpoint`. Both loops skipped it. The no-op refresh client threw `UnsupportedOperationException` on the next refresh attempt — silent until a user's token expired. The fix exposes `AppleAuthenticationProvider.wellKnownTokenEndpoint("apple")` as a static lookup, used as a fallback when config omits the endpoint. It also uses `privateKey` as the client secret for Apple refresh, matching how `AppleConfig.clientSecret()` works in the auth flow.

**Classpath scanning happened twice.** Both `authenticationProviders()` and `oAuthTokenManagerCore()` called `OAuthProviderDefinitionLoader.discoverAll()` independently — each one opening streams, reading manifests, and parsing JSON. The fix extracts the discovery into a `@Singleton` producer method (CDI) or `@Bean` method (Spring) that both consumers inject. One scan, two consumers.

**Config couldn't override scopes.** Discovered providers took scopes exclusively from their JSON descriptor. If you wanted to add `drive` scope to Google without forking the descriptor file, you couldn't. The fix adds an optional `configScopes` parameter to `OAuthProviderDefinitionLoader.merge()` — when non-null and non-empty, it replaces the descriptor defaults. The existing 3-argument overload delegates to the new one with `null`, so nothing breaks.

Three fixes, same root cause: the refactor assumed all providers would fit one of two paths — classpath-discovered with full metadata, or config-defined with explicit endpoints. Apple fits neither. The well-known endpoint fallback, the scope override, and the cached scan are all about handling the cases between those two clean paths.
