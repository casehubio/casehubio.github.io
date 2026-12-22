---
layout: post
title: "Teaching OAuth Providers to Sign Their Own Secrets"
date: 2026-12-22
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [authn, oauth, jwt, apple, design]
---

# Teaching OAuth Providers to Sign Their Own Secrets

CaseHub's `ConfigurableOAuthAuthenticationProvider` has one job: take a JSON definition and turn it into a working OAuth provider. GitHub, Microsoft, Discord, LinkedIn — all driven by a few lines of JSON. But Apple has been a holdout. It's the only provider still hardcoded as its own class.

The reason is the client secret. Every other provider hands you a static string — your app's client secret, pasted from a developer console. Apple gives you a private key and expects you to generate a short-lived JWT on every token exchange. ES256-signed, with your team ID, key ID, and a 180-day expiry baked into the claims. The current `OAuthConfig.clientSecret()` returns a `String`. A signed JWT generated on the fly doesn't fit that contract.

## The emailFallback warm-up

Before tackling the JWT design, we landed a small change that had been queued: `emailFallback` for OAuth identity mapping. Microsoft's Graph API returns `mail` for the user's email, but `mail` can be null for personal accounts without a mailbox. The reliable alternative is `userPrincipalName`, which is always populated and typically in email format.

We added `emailFallback` mirroring the existing `nameFallback` pattern — same field on `IdentityDescriptor`, same resolution logic in `extractIdentity()`, same pass-through at every conversion site. The fallback check slots between the primary email field and the `emailEndpoint` HTTP fallback, so the resolution chain is now: primary field → `emailFallback` from the same response → secondary HTTP endpoint. Cheapest option first.

## Designing the strategy

The JWT problem needed a real design pass. The core question: how do you make `clientSecret()` return a freshly signed JWT without breaking the contract for every existing provider?

We settled on a `ClientSecretStrategy` interface — a single `resolve()` method with two implementations. `StaticClientSecret` wraps the existing string and returns it unchanged. `JwtClientSecret` generates a fresh ES256 JWT on every call. `ProviderDefinition` replaces its `String clientSecret` component with a `ClientSecretStrategy`, and its `clientSecret()` accessor delegates to the strategy. All existing providers continue to work through compact constructors that wrap their secret in `StaticClientSecret`.

![Client secret strategy resolution](images/client-secret-strategy.svg)

The design review caught something I'd initially missed. My first approach had `ConfigurableOAuthAuthenticationProvider` overriding `exchangeToken()` to swap in the JWT. The reviewer pointed out that `ProviderDefinition` already implements `OAuthConfig`, so `clientSecret()` is called in multiple places — not just token exchange, but also token refresh via `HttpTokenRefreshClient` and provider config seeding. If only `exchangeToken()` knew about the strategy, every other path would still get the raw static secret. Making `ProviderDefinition.clientSecret()` delegate to the strategy fixes all callers transparently.

## Signing details

Apple's JWT needs ES256 — ECDSA with P-256 and SHA-256. Java's `Signature.getInstance("SHA256withECDSA")` handles the signing, but it produces DER-encoded signatures. RFC 7518 §3.4 mandates P1363 format: raw `r ∥ s`, each zero-padded to 32 bytes. So there's a DER→P1363 conversion step, plus the reverse for signature verification in tests.

Apple distributes its private keys as `.p8` files in SEC1 format (`BEGIN EC PRIVATE KEY`), but Java's `KeyFactory` expects PKCS#8 (`BEGIN PRIVATE KEY`). The key loader detects the PEM header and prepends the PKCS#8 `AlgorithmIdentifier` for secp256r1 when needed — 26 bytes of ASN.1 boilerplate that lets both formats work without asking operators to convert their keys.

None of this requires external dependencies. `java.security.Signature`, `java.security.KeyFactory`, and `Base64` cover everything.

## Implementation: strategy first, then elimination

The implementation fell into two parts. First, the strategy infrastructure: `ClientSecretStrategy` and its two implementations, then threading the strategy through `ProviderDefinition`, `ProviderDescriptor`, `merge()`, `ProviderRefreshConfig`, and both the Quarkus and Spring wiring. Every caller that previously touched a raw `clientSecret` string now goes through the strategy — initial authentication, token refresh, and runtime provider reconfiguration all use the same path.

The interesting wiring decision was where the JWT configuration fields — `privateKey`, `teamId`, `keyId` — should come from. The JSON provider definition declares the *shape* of the JWT (`algorithm`, `audience`, `expirySeconds`), but the actual credentials come from external config (`AuthnConfig.SocialProvider`). This follows the same pattern as `clientId` and `redirectUri`: the JSON file describes the provider, the deployment config supplies the secrets. The `merge()` method brings both sides together.

The second part was more satisfying: deleting `AppleAuthenticationProvider`. But Apple has two quirks that `ConfigurableOAuthAuthenticationProvider` didn't handle. The identity endpoint problem was the bigger one — Apple has no userinfo endpoint. Identity claims (`sub`, `email`, `email_verified`) arrive inside the `id_token` JWT from the token exchange response. Every other provider returns them from an HTTP endpoint.

The fix was straightforward. When `identityEndpoint` is null, `extractIdentity()` parses the `id_token` via `JwtUtils.parsePayload()` instead of calling `fetchUserInfo()`. Same identity mapping logic, different data source. If both are missing, it throws — there's no silent fallback.

![Identity resolution — two paths](images/apple-identity-resolution.svg)

Apple's second quirk is `response_mode=form_post` — an authorization parameter that the base class didn't support for JSON-driven providers. We added `additionalAuthParams` as a `Map<String, String>` on `ProviderDescriptor` and `ProviderDefinition`, forwarded through `additionalAuthorizationParams()`. Apple's JSON definition declares `{"response_mode": "form_post"}` and the base class handles the rest.

With both extensions in place, `apple.json` looks like any other provider definition:

```json
{
  "method": "apple",
  "displayName": "Apple",
  "clientSecretStrategy": {
    "type": "jwt",
    "algorithm": "ES256",
    "audience": "https://appleid.apple.com"
  },
  "additionalAuthParams": {
    "response_mode": "form_post"
  }
}
```

The hardcoded `AppleAuthenticationProvider` and all its special-case wiring in `AuthnBeans` and `AuthnSpringAutoConfiguration` are gone. Net result: 162 lines deleted. Apple is now one of seven JSON-driven providers, indistinguishable from the rest at runtime.

## What this opens up

The `clientSecretStrategy` block in the JSON schema is provider-agnostic. Any future OAuth provider that uses JWT client authentication — some Microsoft Entra configurations, custom OAuth servers with mTLS alternatives — gets the same treatment without a new provider class. The ID-token identity path is equally general: any OIDC provider that returns claims only in the `id_token` can use it by setting `identityEndpoint` to null.

The deferred item worth noting: Apple's `apple.json` doesn't yet have a `name` identity mapping. Apple delivers the user's name only on the *first* authorization — subsequent token exchanges omit it entirely. That needs a persistence-aware identity merge, not a simple mapping field. It's a known limitation, not a gap in the strategy framework.
