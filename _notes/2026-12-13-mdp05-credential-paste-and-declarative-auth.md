---
layout: post
title: "Credential paste and declarative auth gating"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [pages-auth, pages-runtime, credentials, session, auth, lit, web-components]
series: issue-793-site-options-auth
---

# Credential paste and declarative auth gating

The credential vault, done in the previous session, manages your keys — rotate, revoke, see the access audit. But before any of that works, someone has to actually give the platform the secret. That's what `<pages-credential-paste>` is for: the moment a user opens their password manager, copies the API key, and hands it to the system.

![Credential lifecycle: paste, vault, agent resolution](images/2026-12-13-credential-paste-lifecycle.svg)

The design is intentionally minimal. Provider picker (from a known list or free-text), credential type, name field, secret input with show/hide toggle, optional expiry. Submit emits a `credential.paste-request` event carrying the full payload including the raw secret; the host handles the POST. One shot — the component isn't a form in the traditional sense, it's a handoff point.

Code review caught a property violation in the first implementation: state wasn't cleared after emit. For something marketed as one-time entry, that's a problem — if the host's submission fails silently, the secret sits in memory and the user has no indication they should retry. The fix is to clear secret, name, and expiry immediately after the event fires. The host signals success or failure through `loading` and `error` props.

The same review caught a subtler logic bug: `_onProviderSelect` had two branches that collapsed to the same thing. The intent was "auto-populate name from the selected provider, but preserve it if the user has already typed something." The implementation ignored the user's input regardless. One of those bugs you can stare at and miss because the two branches look like different logic even when they aren't.

A third fix: the submit guard originally required only a non-empty secret. It now also requires a non-empty providerKey — there's no point storing a credential with no provider identity.

## Why the runtime doesn't create an AuthController

The bigger work this session was `SiteOptions.auth` — giving the YAML-driven runtime first-class production auth support. When an app builder sets `auth: { baseUrl: '/api' }` in their site options, the runtime now auto-creates a `SessionBridge`, wires its `tokenFn` into all data providers and the page API client, and gates navigation to protected pages when no session exists.

The original proposal said the runtime should create both `SessionBridge` *and* `AuthController`. I went with `SessionBridge` only. The distinction matters: `AuthController` is a UI state manager — it fetches provider lists, connections, and credentials and sets them as properties on attached DOM elements. It needs a live element in the DOM to do anything useful. The runtime shouldn't be scanning the DOM for specific element names. The runtime just needs `tokenFn`, and `SessionBridge` provides exactly that via its own document-level event listener that picks up `auth.session-created` from wherever in the page it fires.

![SiteOptions.auth: wiring diagram](images/2026-12-13-auth-runtime-wiring.svg)

The session gate sits inside `navigateInternal`, the single function all navigation flows through. When a page has `auth.required: true` in its YAML definition and there's no active session, the gate redirects to `loginPage` (or the site-level `loginRedirect`) instead of proceeding. `bridge.destroy()` runs in `dispose()` to deregister the document event listeners.

Code review flagged a correctness issue in the gate: if the login page itself accidentally has `auth.required: true`, the gate fires again on the redirect, causing infinite recursion down to a stack overflow. Fixed with one comparison: `loginPath !== path`. The recursion guard only prevents self-loops — a true cycle (page A redirects to B, B redirects to A, both gated) would still blow up, but that's a configuration error that doesn't have a clean runtime recovery.

## The parser wasn't a catch-all

The design spec said no parser changes were needed — YAML `auth` blocks would fall through the existing props catch-all. That was wrong, and the error came from assuming how the parser probably works rather than reading it.

The page parser in `pages-ui` explicitly maps only known fields (`name`, `dataScope`, `save`) into `props`. Anything else at the page level is ignored. An `auth:` block in the YAML would have been silently dropped, and gated pages would behave as if ungated with no error. One line fixed it:

```typescript
...(p['auth'] !== undefined && { auth: p['auth'] }),
```

It's a small change, but the lesson is worth recording: specs should be verified against code, not against reasonable assumptions about how the code probably works. "Props is a catch-all" is a reasonable assumption that happened to be false.

The two issues this closes — credential paste and declarative auth gating — are the last UI-side pieces before provider-scoped token forwarding in the data layer, which is a different kind of problem. That one's about threading the right credential to the right provider endpoint at query time.
