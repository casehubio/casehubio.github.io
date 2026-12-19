---
layout: post
title: "Credential entry points: the UX that wrote itself through argument"
date: 2026-12-19
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, ux, credentials, oauth, provider-status-row]
series: issue-831-provider-status-row-ux
---

# Credential entry points: the UX that wrote itself through argument

I started with an issue that described three entry-point states for the provider-status-row: "Connect" when OAuth is configured and no credentials exist, "Paste token" when not configured, "+ Add" when credentials already exist. The issue was clear, the states were well-defined, the implementation was straightforward. It was also wrong.

The first implementation landed cleanly. Tests passed. Then I looked at it in the gallery and immediately saw the problem Claude hadn't caught: the Server tab was showing a completely different component (`provider-admin`) from the Client tab (`credential-management`). Two tabs rendering different things, neither showing the new code.

That started a conversation about what the gallery should actually look like, which turned into a conversation about what the credential UX should actually be.

## The design that emerged

The original three-state entry point — Connect, Paste token, or + Add depending on provider state — collapsed under its own weight. I kept pointing out contradictions: "Connect" implies the user is reconnecting something that already exists, but no credential has been created yet. "+ Add" with a choice panel is two clicks where one would do.

What survived: two direct buttons per provider. `+ OAuth` starts the OAuth flow immediately. `+ Token` opens the paste form. No intermediate choice panel. No "Connect" at the provider level — that word belongs on individual credential rows, where it means "authenticate this specific credential."

![Credential entry point model](images/2026-12-19-credential-entry-points.svg)

Each credential row owns its lifecycle: Connect, Disconnect, Delete for OAuth; Rotate, Revoke, Delete for pasted tokens. The provider-level buttons only create new credentials. A provider can hold zero to many.

## The backend assumption that wouldn't die

The examples server had a helpful feature: it synthesised a DISCONNECTED connection record for every configured provider that lacked an active connection. The intent was reasonable — show the user what's available to connect. The effect was an un-deletable phantom row.

Click Delete on a synthesised row: the backend disconnects (nothing to disconnect), refreshes, re-synthesises the DISCONNECTED row. The row comes back. I tried scoping the synthesis to configured-only providers, which fixed the "phantom rows for unconfigured providers" case but created a new one: configured providers with no real connection showed a permanent DISCONNECTED row that Delete couldn't remove.

The fix was to stop synthesising entirely. `listConnections` now returns only real connections. Configured providers show `+ OAuth` and `+ Token` as entry points — no credential row until the user creates one. Delete removes the connection record and the row disappears for real.

## The platform boundary

The 1..N model — multiple OAuth credentials per provider per user — hit a wall at the platform API. `OAuthTokenStore` keys by `(actorId, provider, tenancyId)`: one token per provider per user. A second `+ OAuth` click on the same provider overwrites the first connection rather than creating a new one.

The platform team has since added `name` and `isDefault` fields to `ServiceConnection` and `OAuthTokenRecord`, with `findByName`, `deleteByName`, and `findAllForProvider` methods on the token store. The pages UI is already built for 1..N — the next step is wiring the named-connection API end-to-end.

That work is tracked in a follow-up issue. The UI side shipped without it; the backend side is ready.
