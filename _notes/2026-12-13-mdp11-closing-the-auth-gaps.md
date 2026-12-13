---
layout: post
title: "Closing the Auth Gaps"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, testing, typescript, lit, provider-discovery]
---

# Closing the Auth Gaps

Two issues today that share the same underlying idea: the existing auth code worked, but only the pessimistic path was proven.

## The test that wasn't there

After the auth gate navigation test landed in #809, there was an obvious hole: the test only covered the blocked path. No session, navigate to `/private`, get redirected to `/login`. Passes. But a regression that *always* redirects — regardless of session state — would have passed it too.

![Auth gate decision tree and the gap in test coverage](images/2026-12-13-mdp11-auth-gate-test-gap.svg)

The fix for #811 is a single test: seed `sessionStorage` with a valid token before calling `loadSite`, navigate to `/private`, assert that `site.state.currentPage` becomes `'private'`. The tricky part was knowing *when* to seed the storage. `SessionBridge` reads existing storage in its constructor, and there's also a startup gate that runs during `loadSite`. Seeding before the call covers both. The token format is the same `StoredSession` JSON the bridge writes after a successful auth — `{ accessToken, expiresAt }` — with an `expiresAt` far enough in the future that `isExpired()` returns false.

One test, one commit, one gap closed.

## Provider IDs were a lie

The bigger issue was #812. When `AuthController` calls `GET /connections/list-providers`, the platform (since platform#1097) returns enriched objects:

```json
{ "providerId": "google", "displayName": "Google", "type": "oauth", "scopes": ["openid","email","profile"] }
```

But `ListProvidersResponse` was still typed as `providers: string[]`. The controller was deserialising the enriched object, discarding everything except the fact that it existed, and setting a bare string array on the attached elements. `login-page` was rendering `provider="google"` with the brand registry supplying the display name — which works fine until a new provider appears that the registry doesn't know about.

The fix is conceptually straightforward: thread `ProviderConfig[]` from the response type through to the UI components. Claude and I did it in five steps — type declaration, controller update, `connect-button` enrichment, `login-page` update, `connection-management` update — each with a failing test first.

![ProviderConfig propagation from server through controller to UI](images/2026-12-13-mdp11-provider-config-flow.svg)

The design decision I found most interesting was name resolution priority. Three sources know a provider's display name: the server (`ProviderConfig.displayName`), the client brand registry (`ProviderBrandRegistry`), and the raw ID. The right priority is server first — the server is now the canonical metadata source for capability information — with the brand registry as fallback for callers who don't pass the new prop, and the raw ID as the last resort. So `connect-button` now resolves:

```ts
const displayName = this.displayName ?? brand?.displayName ?? this.provider;
```

That ordering means the existing tests (which don't set `displayName`) continue to work exactly as before. The brand registry still owns icons and colours — it just no longer needs to be the source of truth for display names.

**One type error caught in review:** the initial `ProviderConfig.type` declaration was `'oauth' | 'webauthn' | string`. TypeScript collapses this to plain `string` — the literals are subsumed. The filter in `login-page` (`p.type === 'oauth'`) works at runtime, but the type offers no autocomplete and no narrowing. The fix is `'oauth' | 'webauthn' | (string & {})`: the intersection keeps the literals as distinct union members for the type system while still accepting any future string the server returns. It's a pattern worth filing away — open discriminated unions that need to remain extensible without collapsing.

For `login-page`, filtering to `type === 'oauth'` before rendering connect buttons means webauthn-type providers are silently dropped. That's the right behaviour: passkey sign-in already has its own component below the divider, and showing a connect button for a webauthn provider would start a popup flow that makes no sense.

The `connection-management` enrichment is simpler — it already iterates `connections` (which are OAuth connections by nature), so there's no filtering to do. It just looks up the matching `ProviderConfig` by `providerId` and forwards it to each `provider-status-row`, which now prefers `providerConfig.displayName` over its brand registry lookup when the prop is set.

Slack and Discord will appear automatically once the platform lands their providers (#1098, #1099). The pages side is ready.
