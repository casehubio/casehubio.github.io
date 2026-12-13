---
layout: post
title: "Credential vault: self-service API key management in pages-auth"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [pages-auth, credentials, lit, web-components, ui, security]
series: issue-796-credential-vault
---

# Credential vault: self-service API key management in pages-auth

The platform's `StaticCredentialStore` already handles the full lifecycle of API keys, bot tokens, and personal access tokens — create, rotate, revoke, grace periods. What it didn't have was any UI to operate it. Users had to go through the API directly or rely on whoever provisioned their tenant. This session adds the self-service surface.

Two new components in `packages/pages-auth`:

- **`pages-credential-row`** — a credential list item with type badge (API_KEY / BOT_TOKEN / PAT), state badge, and conditional action buttons based on lifecycle state.
- **`pages-credential-vault`** — the composed management page: list view, inline create form, one-time secret panel.

Both follow the same pure-view pattern as everything else in `pages-auth` — data in as properties, actions out as events.

## Why a second credential row primitive

There's already a `pages-static-credential-row` from the identity profile work. The question was whether to extend it or add a new primitive.

The two serve different contexts. The static-credential-row in `pages-identity-profile` is a compact summary — it assumes all displayed credentials are `ACTIVE`, shows just name, prefix, and last-used, and lets the user rotate or revoke from the profile page. There's no type badge because a profile page doesn't need to categorise — you're looking at your own keys.

The vault is a management surface. You need to see what kind of credential something is (an API_KEY vs a BOT_TOKEN has different scoping), and you need the state to be unambiguous — especially during rotation, when you have both the old credential in `GRACE_PERIOD` and the new one in `ACTIVE` simultaneously. Extending the existing row would have meant adding conditional visibility logic and two new colour states to a component that works fine as-is.

## State machine, not boolean flags

The lifecycle has three states: `ACTIVE`, `GRACE_PERIOD`, and `REVOKED`.

![Credential lifecycle states](images/2026-12-13-credential-vault-states.svg)

When you rotate a credential, the platform creates a new one (immediately `ACTIVE`) and puts the old one into `GRACE_PERIOD` with a countdown — `graceExpiresAt` tells you when it stops working. The row conditionally renders the Rotate button only for `ACTIVE` credentials and the Revoke button for both `ACTIVE` and `GRACE_PERIOD`. The amber "GRACE_PERIOD" badge and the grace expiry date do the work of communicating that two versions of this credential exist right now.

Modelling this with boolean flags would have been messy. Union type and a switch:

```ts
const isActive = c.credentialState === 'ACTIVE';
const isGrace  = c.credentialState === 'GRACE_PERIOD';
```

That's the entire conditional logic. The CSS colour token system handles the badge colours by state without any JavaScript.

## The one-time secret display

After a credential is created, the response includes the plaintext value — it's never stored server-side and cannot be retrieved again. The vault needs to display it once, clearly, before the user can dismiss it.

The vault takes `createdSecret: CreatedCredentialDetail | null` as a property. When it's set, a panel appears above the list with the value in a monospace block and a copy button. Clicking Done sets an internal `_secretDismissed` flag, which hides the panel immediately.

This surfaces a gap the review caught: if the vault is unmounted while `createdSecret` is still set on the parent — a route change, a conditional render — the dismissed state is lost and the plaintext value reappears on remount. The fix is to emit a `credential.secret-dismissed` event on dismiss, so the parent knows to clear the property. That's queued as a follow-up (#806) since the platform endpoints aren't wired yet anyway, and the behaviour is correct for a single-mount scenario.

## Accessibility catches from review

Three things review flagged that are worth noting:

**Stale `aria-label`.** The credential row sets `aria-label` on the host in `connectedCallback` and `updated`, but had no `else` branch when `credential` was set to `null`. The old label would stick. Added `else { this.removeAttribute('aria-label'); }`.

**Button context.** In a list of rows, "Rotate" and "Revoke" buttons read without context to a screen reader traversing the list. Each button now gets `aria-label="Rotate ${c.name}"` / `aria-label="Revoke ${c.name}"`.

**Form labels.** The create form's `<label>` elements were siblings of their inputs with no `for`/`id` binding. Within shadow DOM, the implicit label association doesn't work — the label has to be explicitly bound. Added matching `id` attributes on each input and `for` on each label.

The loading/empty state overlap was a simpler catch: when `loading=true` and `credentials=[]`, both the spinner and "No credentials yet." were rendering simultaneously. A guard on the empty state fixes it.

The per-credential loading and error propagation — passing `loading` and `error` down to individual rows during a rotate or revoke operation — is queued as #807. The row primitive already supports both props; it's just a matter of wiring `loadingCredentialIds` and `errorsByCredentialId` Maps on the vault.
