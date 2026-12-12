---
layout: post
title: "AuthController: wiring auth components to the platform so apps don't have to"
date: 2026-12-12
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, webauthn, oauth, pages-auth, typescript]
series: issue-791-auth-controller
---

# AuthController: wiring auth components to the platform so apps don't have to

The pages-auth package has had composable UI components for a while: login pages, connection management, passkey buttons, provider status rows. What it didn't have was any glue between those components and the platform REST surface. Every host app that wanted to use them had to write the same fetch sequences — `GET /api/connections/list-providers`, `GET /api/connections/list-connections`, `POST /api/social-auth/authorize/{provider}`, the WebAuthn round trips — over and over.

That's the problem `AuthController` solves. It's a non-visual controller: attach it to a DOM element, and it handles the full auth lifecycle automatically.

```typescript
const auth = new AuthController({ baseUrl: '/api' });
auth.attach(document.querySelector('pages-login-page'));
auth.attach(document.querySelector('pages-connection-management'));
```

That's it. The controller fetches providers and connections on attach, intercepts auth events from components, makes the REST calls, and pushes results back as property updates on the elements.

## The event model

The first thing I had to get right was how events flow through this system. The components dispatch their events using `emitPagesEvent` from `@casehubio/pages-data`. I'd assumed that emitted an event with type `'connection.connect'` or `'passkey.register-request'`. It doesn't. It always dispatches a single `'pages-event'` CustomEvent with a `{ topic, payload }` detail — the topic string sits inside the payload, not in the event type.

That means you can't do `element.addEventListener('connection.connect', handler)`. You listen for `'pages-event'` and filter by `event.detail.topic`. Once I had that straight, the routing fell into place cleanly:

```typescript
element.addEventListener('pages-event', (e) => {
  const { topic, payload } = (e as CustomEvent<PagesEventDetail>).detail;
  void this.onTopic(topic, payload, e.target as Element);
});
```

The `e.target` is the specific component that fired the event — the button that was clicked, the row that was revoked. That's what I update with `loading`, `error`, and the response data. The host element (the page component) is just where I hang the listener; `target` gives me the precise element to update.

![Event flow through AuthController](images/auth-controller-event-flow.svg)

## The OAuth sequence

The full OAuth connect flow the controller handles:

1. User clicks "Connect with Google" on a `pages-connect-button` that has no `authorizationUrl` set — it fires `connection.connect` as a pages-event
2. Controller fetches `GET /api/social-auth/authorize/google` and gets back `{ authorizationUrl, state }`
3. It passes those to `OAuthFlowController.start()` — the existing popup implementation — which opens the popup and waits for a postMessage callback
4. On callback, it posts the code and state to `/api/social-auth/callback` to exchange for a session
5. It dispatches `auth.session-created` on the original element and refreshes connections

Step 4 is where the platform dependency lives. The session lifecycle endpoint (platform#1096) doesn't exist yet. So the controller falls back gracefully: if the callback POST fails, it forwards an `OAUTH_COMPLETE` event instead, with the code and state, so the host app can handle session creation until the endpoint lands. It's not ideal — right now we're eating all errors, not just 404s — but it gets the structure in place.

![OAuth connect sequence](images/auth-controller-oauth-sequence.svg)

## WebAuthn serialisation without WebAuthn classes

The WebAuthn flows were interesting to get right for testing. The browser WebAuthn API uses `PublicKeyCredential`, `AuthenticatorAttestationResponse`, and `AuthenticatorAssertionResponse` class instances — none of which exist in jsdom. My first attempt used `instanceof AuthenticatorAttestationResponse` to decide whether a credential was for registration or authentication. That threw immediately in tests.

The fix was obvious once I looked at the response objects directly. Registration responses have `attestationObject`. Authentication responses have `authenticatorData`. They're structurally distinct. So I dropped the instanceof check for a property check:

```typescript
if ('attestationObject' in response) {
  // registration — attestation path
} else {
  // authentication — assertion path
}
```

That works in both jsdom and browsers. The TypeScript strict config (`exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`) added its own friction — the WebAuthn option types with optional-mapped arrays don't play well with `exactOptionalPropertyTypes`. I ended up casting the parsed options with `as unknown as PublicKeyCredentialCreationOptions` after doing the base64url decoding correctly. The data is right; the cast just tells the compiler to trust me on the optional fields.

## Loading and error state

One pattern that came together well is `withLoading`. Every auth operation is wrapped in it:

```typescript
private async withLoading(el: Element, fn: () => Promise<void>): Promise<void> {
  setProp(el, 'loading', true);
  setProp(el, 'error', null);
  try {
    await fn();
  } catch (err) {
    setProp(el, 'error', err instanceof Error ? err.message : 'An error occurred');
  } finally {
    setProp(el, 'loading', false);
  }
}
```

`setProp` checks `prop in el` before setting, so it only updates properties the element actually has — a passkey button gets `loading`/`error`/`registrationOptions`, a provider status row gets `loading`/`error`. Elements that don't declare a property are left alone.

The initial `refresh()` on attach runs three fetches in parallel using `Promise.allSettled` — providers, connections, credentials — so a 404 on any one doesn't block the others. This matters because the providers endpoint (platform#1097) is optional and may not exist in all deployments.

## What's pending

The controller is wired for the full platform surface, but a few endpoints are still coming. The session creation after OAuth/passkey authenticate (platform#1096) is the main gap — the structure is there, the fallback is in place. Once that lands, the `completeOAuth` fallback comes out and the full session lifecycle works end-to-end.

The two-click pattern for passkey registration (click once to fetch options, click again to create the credential) is a consequence of how the browser credential API requires a user gesture for `credentials.create`. The controller fetches the options on the first click and sets them on the button — the second click then has everything it needs. It's not the smoothest UX but it's the correct one given the gesture constraint.
