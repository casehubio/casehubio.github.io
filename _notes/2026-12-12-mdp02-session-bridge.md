---
layout: post
title: "SessionBridge: wiring auth success to the data layer's tokenFn"
date: 2026-12-12
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, session, tokenFn, pages-auth, typescript]
series: issue-792-session-bridge
---

# SessionBridge: wiring auth success to the data layer's tokenFn

Yesterday's `AuthController` handled the interaction side: it listens for user actions on auth components and translates them into REST calls. What it couldn't do was connect the result — an `auth.session-created` event carrying an access token — to the data layer. That connection is a surprisingly thin piece of plumbing, but without it you have a login flow with nowhere for the token to go.

`SessionBridge` is that plumbing.

```typescript
const session = new SessionBridge({ baseUrl: '/api', storageKey: 'my-app-token' });

// Wire this into SiteOptions or directly into ServerQueryClient / ServerRelayProvider
const tokenFn = session.tokenFn;
```

The bridge listens for `auth.session-created` on `document`, stores the access token in sessionStorage, and provides `tokenFn: () => string | null` — the contract that every server-side data provider in the stack already knows how to consume. `ServerQueryClient`, `ServerRelayProvider`, `PageApiClient`, and `createRestLayoutStore` all call `tokenFn()` per-request and add an `Authorization: Bearer <token>` header when it returns a value.

## What the bridge actually does

On construction it checks whether a valid session already exists in storage, so the token survives a page reload without a re-login. It also sets up two event listeners on `document`:

- `pages-event` with topic `auth.session-created` → stores the token and schedules a refresh timer
- `pages-auth-expired` → clears the session so `tokenFn` immediately starts returning null

The `pages-auth-expired` event is what the data layer dispatches when it receives a 401. Without the bridge, a 401 would leave a stale token in storage and every subsequent request would fail in the same way. The bridge handles it: on the first 401, the token is cleared, `tokenFn` returns null, requests go out without an Authorization header, and the UI can respond however it's configured to.

![SessionBridge lifecycle](images/session-bridge-lifecycle.svg)

## Token refresh

If the session includes a refresh token, the bridge schedules a proactive refresh `refreshThresholdSeconds` (default: 300s) before expiry. When the timer fires it POSTs to `/api/sessions/refresh` with the refresh token. If that succeeds the new session is stored and the timer is rescheduled. If it fails — for any reason — the session is cleared and `pages-auth-expired` is dispatched.

The refresh endpoint (platform#1096) isn't deployed yet, so the timer fires but gets a 404, which falls into the failure path: the session clears and the user sees the login UI again. That's the correct degraded behaviour for now. Once the endpoint exists the refresh will work end-to-end.

![tokenFn data flow through the data layer](images/session-bridge-token-flow.svg)

## Two fixes that came out of the AuthController review

A code review of yesterday's `AuthController` surfaced two spots where errors were being silently dropped.

**attach() refresh** — `attach()` called `void this.refresh()` with no error handling. If all three initial fetches failed (backend unreachable), the element would sit in its default empty state with no indication anything went wrong. `Promise.allSettled` was doing the right thing for partial failures — a 404 on the providers endpoint (platform#1097 pending) shouldn't block the connections fetch — but when all three fail that signals the backend is completely unreachable. Now `refresh()` throws in that case and `attach()` catches it and sets `error` on the element.

**completeOAuth() errors** — The OAuth callback step was catching everything and always emitting `OAUTH_COMPLETE` as a fallback. That was designed for the period before the session creation endpoint (platform#1096) exists: if the endpoint returns 404, forward the code to the host app to handle. But the catch was too broad — a 500 from the callback endpoint would get the same treatment as a 404, making it invisible as an error. Now 4xx responses fall back to `OAUTH_COMPLETE` and 5xx + network errors rethrow, which lets `withLoading` put the message on the element's `error` property where the user can actually see it.

## What's next

The session endpoints on the platform side (platform#1096) are the remaining dependency. Once those land, the OAuth flow goes end-to-end: connect button → popup → code exchange → JWT → `auth.session-created` → `SessionBridge` stores it → every data request is authenticated. The bridge is already wired for that; it just needs the JWT to arrive.
