---
title: "Provider-scoped token forwarding in the data layer"
date: 2026-12-13
author: mdp
entry_type: note
subtype: diary
projects: casehubio/casehub-pages
series: issue-797-provider-scoped-token-forwardi
tags: [auth, data-layer, oauth, session-bridge]
---

There's a class of backend that sits between Pages and a third-party API — a proxy that calls Google Calendar, GitHub, or similar on the user's behalf. The backend needs two things to do its job: a session JWT to verify who the user is, and a provider-scoped OAuth token to actually make the API call. Until today, `ServerQueryClient` only sent the first.

The gap was always visible. `DataProviderConfig.serverQuery` had a `tokenFn` for the session token, but nothing for provider tokens. Any backend that needed one had to either fetch the token itself (pulling in a platform dependency it shouldn't need) or ask the browser to include it in the request — which had no mechanism. The header-forwarding design we went with keeps stateless backends stateless: they receive both credentials in HTTP headers and don't need to call platform services on every request.

## What changed

The request flow is now:

```
Authorization: Bearer <session-jwt>        ← identity
X-Provider-Token-Google: <access-token>    ← delegation
```

![Request flow before and after provider-scoped token forwarding](images/provider-token-request-flow.svg)

The capitalisation convention — `google` becomes `X-Provider-Token-Google` — matches what you'd expect from an HTTP header formatter. It's one `charAt(0).toUpperCase()` call in the client, and the backend just reads the header it needs.

The changes touch three layers. In `pages-data`, `DataProviderConfig.serverQuery` gets an optional `providerTokens?: Record<string, () => string | null>`, and `ServerQueryClient` gains a fourth constructor parameter that iterates the map and injects headers. The resolver threads the config field through to the client — a one-line addition. In `pages-auth`, `SessionBridge` gets a `providerTokenFn(provider)` factory.

## The synchronous contract problem

Provider tokens come from an HTTP call to `/api/connections/access-token/{provider}`. That call is async. The existing `tokenFn` signature — `() => string | null` — is synchronous. Breaking that contract would cascade into the type definitions everywhere `DataProviderConfig` is consumed, so I kept it.

The tradeoff is a first-call-null gap: the first time a page loads, `providerTokenFn('google')()` returns `null` while the fetch is in-flight. The data refresh cycle picks it up on the next poll. For most use cases — calendar widgets, activity feeds — this is fine. If a page were truly blocking on the provider token from the first render, this design would need revisiting.

The in-memory cache (`Map<string, ProviderToken>`) avoids `sessionStorage` deliberately. Provider tokens are connection-scoped, not session-scoped — they're meaningless after `clearSession()` and there's no reason to persist them across page loads.

## A correctness gap the code review caught

The first implementation had a race: an in-flight `fetchProviderToken` that resolved *after* `clearSession()` would write its result back into `providerCache`. On the next render, `providerTokenFn('google')()` would return the previous session's Google token.

For a calendar widget that just reads events, the consequence is cosmetic — wrong calendar. But for backends that use the provider token for user-identity delegation, it's a genuine correctness issue: a newly-authenticated (or unauthenticated) user gets someone else's OAuth token. The fix is a single guard:

```typescript
const body = await res.json() as ProviderToken;
if (!this.readToken()) return; // session was cleared while fetch was in-flight
this.providerCache.set(provider, body);
```

The code review also flagged that concurrent `tokenFn()` calls — normal during a page refresh when multiple datasets share the same provider — would each fire a separate fetch. The last write wins (benign), but it's unnecessary load. An in-flight set deduplicates it:

```typescript
if (this.providerFetchInFlight.has(provider)) return;
this.providerFetchInFlight.add(provider);
try { /* fetch */ } finally { this.providerFetchInFlight.delete(provider); }
```

Both the cache and the in-flight set are cleared on `clearSession()`.

![SessionBridge providerTokenFn cache lifecycle](images/provider-token-cache-lifecycle.svg)

## Consumer wiring

A site that needs Google Calendar access wires it at construction:

```typescript
const bridge = new SessionBridge({ baseUrl: '/api' });

createSite({
  providerConfig: {
    serverQuery: {
      endpoint: '/api/query',
      providerTokens: {
        google: bridge.providerTokenFn('google'),
      },
    },
  },
});
```

`site.ts` already spreads `...options.providerConfig.serverQuery`, so `providerTokens` flows through to the resolver without any changes there. The backend gets both headers on every server-query request; if the provider token isn't ready yet, the header is simply absent and the backend can decide how to handle a missing delegation token.

## What this unblocks

The credential vault (#796) and credential paste (#798) components landed earlier in the branch, but the data layer had no way to deliver a user's GitHub PAT or Google token to the backend for query-time use. This fills that gap. A backend that proxies GitHub search, for example, can now receive `X-Provider-Token-Github: ghs_...` and use it directly — no platform coupling required.

Whether the platform's `/api/connections/access-token/{provider}` endpoint handles token refresh transparently or returns a stale token that the caller needs to retry is still an open question — that's platform#1101's problem, not ours. What we're responsible for is fetching whatever the platform returns and forwarding it. If the backend gets a 401 from Google Calendar, it can dispatch `pages-auth-expired` to trigger a full re-authentication cycle.
