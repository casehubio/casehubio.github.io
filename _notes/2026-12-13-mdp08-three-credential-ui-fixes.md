---
layout: post
title: "Three credential UI fixes"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [pages-auth, credential-vault, credential-paste, accessibility, events]
series: auth-ui-polish
---

# Three credential UI fixes

Three small issues caught during review of the auth UI work, all in `pages-auth`, all closed in the same session.

![Three fixes: secret-dismissed event, per-row state, and back affordance](images/2026-12-13-credential-ui-fixes.svg)

## #806 — The secret panel that came back

`PagesCredentialVault` tracked whether the one-time secret panel had been dismissed using a component-local flag (`_secretDismissed`). That flag is lost on remount. If the parent still holds a `createdSecret` value when the component is unmounted and remounted — during a route transition or conditional render — the panel reappears with the plaintext secret visible again.

The fix is an event: `credential.secret-dismissed` fires when the user clicks Done, carrying the `credentialId`. The parent can clear `createdSecret` on receipt, so on the next mount `createdSecret` is null and the panel doesn't render. The optimistic hide via `_secretDismissed` is preserved — the panel vanishes immediately without waiting for the parent to respond.

The existing test that asserted "no event is emitted on dismiss" was replaced with two tests: one verifying the event fires with the right payload, one verifying the optimistic hide still works.

## #807 — Rotate and revoke with no feedback

`PagesCredentialVault` was rendering `pages-credential-row` elements without threading `loading` or `error` props. After the user clicked Rotate or Revoke, the event fired, the parent called the API — and there was nothing to pass the per-row result back. The row's buttons gave no visual feedback while in flight. Errors were silently dropped.

Two new vault properties address this:

```typescript
@property({ attribute: false }) loadingCredentialIds: ReadonlySet<string> = new Set();
@property({ attribute: false }) errorsByCredentialId: ReadonlyMap<string, string> = new Map();
```

Each row now receives its own `loading` and `error` values derived from these maps. `credential-row` already had both props — this was purely a wiring gap in the vault.

`ReadonlySet` and `ReadonlyMap` are deliberate: the vault should not mutate what the parent gave it.

## #808 — The one-way door

Once a user selected "Other…" from the provider dropdown in `PagesCredentialPaste`, they were committed to the free-text path with no way back. The select was gone and there was no affordance to return to it.

A "← Back" button appears next to the free-text input when a providers list is present. Clicking it resets `_providerCustom` and `_providerKey`, returning the select. It also clears `_name` — `_onProviderSelect` clears it on the way into custom mode, so `_backToSelect` mirrors that on the way out.

The code review caught two things the initial implementation missed: `_name` wasn't cleared on back (leaving a custom-typed name visible against the now-blank select), and keyboard focus fell to `<body>` when the button was removed from the DOM. The fix moves focus to the select after `updateComplete` resolves, satisfying WCAG 3.2.2 (Predictable).

## Pattern

All three issues share the same shape: a component that managed state internally and had no channel for the parent to know what happened or push feedback back in. The fixes in each case are the same kind of thing — an event out, a prop in, or restoring an escape hatch that was missing.
