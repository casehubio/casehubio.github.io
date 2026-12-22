---
layout: post
title: "Enriching the Provider Descriptor"
date: 2026-12-22
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [provider-discovery, credentials, platform-api, authentication, provider-metadata]
---

# Enriching the Provider Descriptor

The provider discovery mechanism landed earlier today — OAuth and non-OAuth providers both show up in `listProviders()` through classpath scanning. That gives the UI a list of providers. What it doesn't give the UI is enough to render them well.

A flat list of "Google, Slack, Telegram, Twilio, Amadeus, Amazon, Shopify, Dial, Numbrrs, Google Maps, Discord, GitHub" is twelve items deep and growing. No grouping, no visual identity, no idea what credentials each one actually needs. The descriptor carried identity — not presentation.

## Categories and Icons

I added `category` and `iconUrl` to `AuthenticationProviderDescriptor`. Both are optional strings that thread through the full parsing pipeline — JSON definition, loader descriptor records, `ProviderDefinition`, and into the final descriptor the UI reads.

![Provider descriptor enrichment — before and after, with credential schema](images/2026-12-22-provider-descriptor-enrichment.svg)

The category assignments map providers to their domain: `messaging` for Telegram, Slack, Discord; `mobile` for Twilio, Numbrrs, Dial; `commerce` for Amazon, Shopify; `travel` for Amadeus; `location` for Google Maps; `development` for GitHub. Google and Microsoft both span multiple connector domains (email, calendar, documents), so they sit in `general`. The UI can now render section headers and group the provider list by domain.

`iconUrl` is the hook for provider logos — the Google "G", the Slack hash, the Telegram paper plane. The field exists; the actual SVG assets don't yet. When absent, the consumer infers a path from the method name by convention.

## Credential Schemas

The more interesting addition is `credentialSchema` — a `List<CredentialField>` on the descriptor that tells the UI what credential fields to collect for each provider. Without it, the UI has to hardcode per-provider layouts or fall back to a single text input.

```java
public record CredentialField(
        String name,
        String label,
        String type,    // "text" or "secret"
        boolean required) {}
```

Each non-OAuth provider now declares its fields in JSON:

```json
{
  "credentialSchema": [
    {"name": "account-sid", "label": "Account SID", "type": "text", "required": true},
    {"name": "auth-token", "label": "Auth Token", "type": "secret", "required": true}
  ]
}
```

Telegram has one secret field. Twilio has two (SID + token). Amazon has two (access key ID + secret). IRC has five (server, port, nick, password, channels) — the most complex form, and the reason the schema needed to be a list rather than a single-field convention.

The `type` field controls UI rendering: `text` for visible input, `secret` for masked input. The UI can render a typed form from the schema alone — no hardcoded per-provider layouts.

## LinkedIn, Microsoft, IRC

Three new providers. LinkedIn is standard OIDC — `sub`, `email`, `name` from the userinfo endpoint, nothing surprising. Microsoft uses Graph API's `/v1.0/me` endpoint which returns `mail` and `displayName` instead of the OIDC-standard `email` and `name`. The existing `nameFallback` field on the identity mapping handles `userPrincipalName` as a secondary name source, though email fallback for accounts where `mail` is null will need its own enhancement.

IRC is the first `server-credential` type — a multi-field credential that isn't a token, isn't an API key, and doesn't use OAuth. It tests the credential schema design at its edges: five fields, two of them optional, one of them a secret.

## What Got Deferred — and What Needs Building

Apple Sign In has a hardcoded `AppleAuthenticationProvider` because its OAuth flow requires a JWT client secret — a short-lived token signed with a private key, not a static string. `ConfigurableOAuthAuthenticationProvider` can't handle that. The fix is a `clientSecretStrategy` abstraction: static string (the current default) vs JWT generation at token exchange time. Once that lands, the hardcoded Apple provider can be replaced with a standard JSON definition — same as every other provider.

Microsoft exposed a gap in the identity mapping: `mail` can be null for personal accounts without a mailbox. The identity descriptor supports `nameFallback` but has no equivalent `emailFallback`. Adding one is a small change that makes Microsoft's identity extraction reliable for all account types.

Decentralising the JSON files to connector modules is a cross-repo move that needs a work-slot spanning platform and connectors.

## Build-Time Validation

We added validation tests that run at the Maven test phase: required fields (`method`, `displayName`) for all providers, valid HTTPS endpoints for OAuth providers, identity mapping completeness, and credential schema field-level checks. These catch the kind of silent failure the loaders were designed to tolerate — a typo in a field name, a missing endpoint, a JSON file that the loader skips with a warning. The tests make that warning a build failure.

Claude caught one gap during the wrap review: `AuthnSpringAutoConfiguration` — the Spring equivalent of the Quarkus `AuthnBeans` — was missing the new fields. Same mapping, different framework wiring, easy to miss when the Quarkus path gets all the attention. The fix mirrors the credential schema mapping from `AuthnBeans` exactly.

The provider count is now fourteen across both discovery paths. Each one carries enough metadata for the UI to render a grouped, branded, correctly-typed credential form without touching any downstream code.
