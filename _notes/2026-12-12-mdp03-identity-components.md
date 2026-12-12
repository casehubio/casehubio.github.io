---
layout: post
title: "Who am I: identity UI lands in pages-auth"
date: 2026-12-12
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [pages-auth, identity, lit, web-components, ui]
series: issue-795-user-identity-profile
---

# Who am I: identity UI lands in pages-auth

After authentication, there was no way for an app built on pages to show users who they were logged in as, or give them any control over their session. The auth machinery all worked — OAuth flows, passkeys, session bridging — but the surface was blank. This session fills that gap.

Two new components are now in `packages/pages-auth`:

- **`pages-identity-badge`** — a compact pill for navbars, showing initials, display name, and auth method. Click it and a popover opens with connected providers and a logout button.
- **`pages-identity-profile`** — a full settings page with four sections: identity details, connected providers, passkeys, and API keys.

Both follow the pure-view pattern everything else in `pages-auth` uses: data arrives as properties, actions leave as events. No fetching inside the components.

![Component architecture](images/2026-12-12-identity-component-architecture.svg)

## The design decision that mattered most

The issue proposal said "data sourced from `/api/identity/me` in one call." That's true for the badge — it only needs the `UserProfile` returned by that endpoint. But the full profile reuses `pages-provider-status-row`, which requires a full `ServiceConnection` with status badges and scope detail, not just a provider name string. So the profile component takes two separate data props: `profile: UserProfile` from `/api/identity/me`, and `connections: ServiceConnection[]` from whatever connections endpoint the app calls. The caller wires them together.

This keeps the components dumb. The fact that two API calls are needed to populate the profile page is the caller's concern, not the component's.

![Data flow](images/2026-12-12-identity-data-flow.svg)

## What we reused

Three of the four sections in `pages-identity-profile` are built entirely from existing primitives: `pages-provider-status-row` for connected providers, `pages-passkey-row` for passkeys, and `pages-passkey-register` at the bottom of the passkeys section. The auth events from those components (connect, disconnect, passkey revoke) bubble naturally through the shadow DOM without any special wiring.

The API keys section needed a new primitive: `pages-static-credential-row`. I modelled it directly on `passkey-row` — same host-level `role="listitem"` and aria-label pattern, same loading/error state, same event dispatch via `emitPagesEvent`. It fires `credential.rotate` and `credential.revoke`, two new entries in `AuthTopics`.

## A shadow DOM detail worth knowing

The badge popover closes when you click outside it. The standard approach — checking `event.target` against the component — breaks in shadow DOM, because the event target as seen from the document is always the host element, not the internal element that was actually clicked. The correct check is `event.composedPath().includes(this)`, which walks the full event path across shadow boundaries.

The outside-click listener is added in `connectedCallback` and removed in `disconnectedCallback`. No leak.

There's a subtler case: if the session expires while the popover is open, `profile` goes null, and the popover should close immediately. I handled this in `willUpdate` rather than `updated` — `willUpdate` fires before the render, so setting `open = false` there doesn't schedule a second update cycle. `updated` would cause Lit to log a warning about cascading updates and trigger a redundant re-render.

## The popover bug review caught

I had the popover styled with `position: fixed` and no coordinates. At scroll position zero in a bare page it looks correct. But `position: fixed` without explicit `top`/`right` values resolves to the element's hypothetical static-flow position, which drifts when the user scrolls. It also breaks when any ancestor has a CSS `transform` — a common situation in navbars that use GPU-composited animations.

The fix is `position: absolute; top: 100%; right: 0;` with `position: relative` on the host. The host already had `position: relative`, so this was a one-line change. The kind of thing that passes visual testing in a simple dev page and fails the first time someone puts the badge in a real navbar.

The reviewer also flagged that the Escape key handler was only on the trigger button, not the popover. If you tab to the logout button and press Escape, nothing happens. The fix: add `@keydown=${this.handleKeydown}` to the popover `div` itself, so the keydown event bubbles to the handler from anywhere inside it.

## What this opens up

Issue #796 is a full credential vault component for managing API keys — rotate, revoke, create. The `StaticCredential` type I added here, and the `pages-static-credential-row` primitive, are the foundation it builds on. The profile page will eventually link to or embed that vault for the API keys section.

The badge is also the first thing a user sees after login. I haven't thought hard yet about what should happen when they click it on a page that already has a settings route — whether the popover should link there instead of duplicating information. Something to revisit when #793 (declarative auth gating in YAML pages) lands.
