---
layout: post
title: "Auth UI Finds Its Home"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, oauth, passkey, webauthn, migration, composability]
---

# Auth UI Finds Its Home

The auth UI components — OAuth connect buttons, passkey registration and authentication, provider status rows, scope lists, a connection management page, and a login page — lived in mosaic. That was wrong. Mosaic sits downstream of connectors, and connectors needs auth UI for its MCP server connection homepage. The dependency arrow pointed the wrong way.

![Dependency direction before and after](images/auth-ui-dependency-direction.svg)

I moved everything into a new `@casehubio/pages-auth` package. Pages is the right tier — it's infrastructure that every CaseHub app can consume, and connectors already depends on it. The dependency direction is now correct.

## What moved

Ten components across three layers, mirroring the architecture that worked well in mosaic:

**Types** — `ServiceConnection`, `WebAuthnCredential`, `ProviderBrand`, `ConsentRequest`, `AuthenticatorTransport`. These are the data contracts between the UI and whatever backend the host app uses. They mirror platform's DTOs structurally but live in TypeScript, in the same package as the components that render them.

**Controllers** — `OAuthFlowController` manages popup-based OAuth2 with origin verification, postMessage callback, and redirect fallback. `ProviderBrandRegistry` maps provider IDs to brand metadata (display name, SVG icon, colour). Ships five built-in providers: Google, GitHub, Slack, Discord, and Apple (new — Apple's brand entry has an empty icon per their trademark policy; apps register their own or use Apple's JS SDK).

**Primitives** — six composable web components:
- `<pages-connect-button>` — branded OAuth button with two modes (connect/signin)
- `<pages-provider-status-row>` — connection status with inline scope list and action button
- `<pages-scope-list>` — expandable granted/missing scope breakdown
- `<pages-passkey-row>` — credential display with transport badges and revoke
- `<pages-passkey-register>` — WebAuthn registration, calls `navigator.credentials.create()`
- `<pages-passkey-authenticate>` — WebAuthn authentication, calls `navigator.credentials.get()`

**Composed pages** — `<pages-connection-management>` assembles status rows and passkey management into a full settings page. `<pages-login-page>` composes connect buttons in signin mode with passkey authentication.

Every component follows the pure-view pattern: data in via Lit properties, actions out via `emitPagesEvent` with topic constants from `AuthTopics`. No fetch logic. The host application wires platform REST endpoints to component properties and handles events. An app builder drops in `<pages-login-page>`, sets its `providers` array, and handles the events — that's the whole integration.

## What it means for composability

The key point is that these are building blocks, not pages. `<pages-login-page>` is one composition, but an app that needs a different layout composes `<pages-connect-button>` and `<pages-passkey-authenticate>` directly. An app that only needs OAuth and not passkeys imports only the OAuth primitives. The barrel export makes everything individually addressable.

The dev-auth-gate in `pages-ui` stays where it is — it mints fake JWTs for local development, a different concern entirely. `pages-auth` is production auth UI; `dev-auth-gate` is dev tooling. They coexist.

## Clean break from mosaic

Both component packages (`connection-manager`, `login-page`) deleted from mosaic along with their examples app pages and documentation references. The auth types remain in `mosaic-core` — other mosaic components still use `ServiceConnection` and `WebAuthnCredential`. The mosaic consumer guide now points to `@casehubio/pages-auth`.

75 tests ported, all passing. Two gallery samples added to the pages showcase: Login Page and Connection Management, both with event logs showing the topic-based communication in action.
