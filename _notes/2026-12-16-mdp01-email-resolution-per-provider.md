---
layout: post
title: "Provider Quirks Belong in the Definition, Not in Code"
date: 2026-12-16
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [oauth, identity, declarative-config, github]
---

# Provider Quirks Belong in the Definition, Not in Code

GitHub's `/user` endpoint returns `null` for the email field when a user has private email enabled. The `user:email` scope grants access to email — but through a separate endpoint, `/user/emails`, that returns a JSON array. We had no way to express this in a provider definition, and the base class threw `UnknownIdentityException` before the provisioner ever saw the request.

Two problems, one principle: provider-specific behaviour should live in the declarative JSON definition, not in branching logic inside the authentication provider.

## The Declarative Pattern

The platform already had `tokenMapping` — a record of optional path overrides for providers whose token response uses non-standard field names. Slack nests its access token under `authed_user.access_token`; instead of writing Slack-specific code, the definition declares the path and the generic provider resolves it. We extended the same pattern to email:

```json
{
  "identity": {
    "externalId": "id",
    "email": "email",
    "emailEndpoint": "https://api.github.com/user/emails",
    "emailPath": "[0].email",
    "name": "name",
    "nameFallback": "login"
  }
}
```

When `email` resolves to null from the primary identity endpoint and `emailEndpoint` is configured, the provider fetches from the secondary endpoint and extracts via `emailPath`. No new subclass. No `if (provider.equals("github"))`. Adding another provider with the same quirk is two lines of JSON.

## Array Path Resolution

GitHub's `/user/emails` returns a JSON array, not an object. The existing `resolveRaw()` utility only handled dot-separated map traversal. We extended it with `[N]` index segments — `[0].email` indexes into the array, then traverses into the object. The same mechanism handles mid-path indexing like `users[0].email` for providers with nested array structures.

The change also widened `resolveRaw` from `Map<String, Object>` to `Object` as its root parameter, since a JSON array response has no map to start from. This required adding `fetchRaw()` to `OAuthHttpClient` — a method that deserialises as `Object.class` instead of forcing everything into `Map<String, Object>`.

## Separating Resolution from Policy

The second fix was more interesting than the first. `resolveOrCreateActorId()` wrapped the entire resolution-and-provisioning chain inside `if (email != null)`. No email, no provisioning, full stop. The base class was making a policy decision — "email is required" — that should belong to the provisioner.

![Email resolution before and after](images/2026-12-16-email-resolution-flow.svg)

We removed the guard. The provisioner always runs now. When email is null, the method skips `resolveByEmail` (can't look up what you don't have) but still calls `provisionFromSocialLogin` with whatever identity fields are available. The existing `UserStoreProvisioner` already rejects unverified emails at line 40 — so null email with `emailVerified=false` returns empty, and the caller throws `UnknownIdentityException` as before. The difference: the provisioner decided, not the base class.

This matters because not every deployment requires email for provisioning. An enterprise SSO provider might provision by external ID alone. The base class shouldn't prevent that.

The `[0].email` path is a best-effort heuristic for GitHub — the API doesn't guarantee ordering. If a provider needs reliable primary-email selection from an array, it needs a custom `extractIdentity` override or filter support in the path DSL. Worth tracking as a future enhancement, but the declarative approach handles the common case.
