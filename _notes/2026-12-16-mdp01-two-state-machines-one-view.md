---
layout: post
title: "Two State Machines, One View"
date: 2026-12-16
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [design, typescript, lit, credential-management, architecture, implementation]
series: issue-829-unified-credential-dashboard
---

# Two State Machines, One View

Connection Management and Credential Management look like the same thing to a user. "What can the platform access on my behalf?" One question, two separate pages, two component trees, two data shapes. I wanted to merge them into a single unified view — and the interesting part turned out not to be the merge itself, but what happens when you try to flatten two genuinely different state machines into one type.

## The state machine problem

OAuth connections carry a three-state model: `CONNECTED`, `PARTIAL` (insufficient scopes), `DISCONNECTED`. Static credentials carry a different three-state model: `ACTIVE`, `GRACE_PERIOD`, `REVOKED`. These don't map to each other. `GRACE_PERIOD` has no OAuth equivalent. `PARTIAL` has no static-credential equivalent. A single `status` field that tries to serve both schemas either becomes a union of six values — breaking any claim of a clean type — or loses information.

The first instinct was to converge everything into a single flat `ProviderCredential` type. We explored that direction and it looked clean on the surface: provider, method, status, done. But Claude's decision review caught the problem immediately — a flat merge collapses incompatible state machines, and the row renderer would need to know which subset of six status values applied to each row anyway. The "simplification" was actually pushing complexity into the rendering layer.

The fix was a tagged union discriminated by `kind`:

```typescript
type ProviderCredential =
  | { kind: 'oauth'; providerId: string; connection: ServiceConnection }
  | { kind: 'generated'; credential: CredentialRecord }
```

![ProviderCredential tagged union — oauth and generated variants with deferred paste variant](images/829-credential-type-union.svg)

Each variant wraps its original backend type unmodified. The row renderer switches on `kind` and renders the right state machine — CONNECTED/PARTIAL/DISCONNECTED for OAuth, ACTIVE/GRACE_PERIOD/REVOKED for generated credentials. No information loss, no vestigial fields.

## What the reviews caught

The design went through two formal adversarial reviews, and they earned their keep. The decision review surfaced gaps I'd glossed over:

**Platform-generated credentials have no provider.** The credential vault's "New credential" flow creates API keys and bot tokens that aren't scoped to any external provider. A flat list keyed by provider has nowhere to put them. We added a separate "Platform Credentials" section below the provider rows.

**Multi-credential per provider.** A user can have both an OAuth connection and a pasted PAT for the same GitHub provider. One row per provider? One row per credential? We went with provider-keyed rows that expand to show all their credentials — matching the user's mental model of "what do I have set up for GitHub?"

**Client secrets in the browser.** The existing `provider-status-row` already sends OAuth client secrets to the frontend via an unsafe cast on `ProviderConfig`. Formalising that into the type would have baked a security problem into the official API. We split it: user-facing `ProviderConfig` gains `configured` and `setupInfo` but explicitly excludes secrets. The admin panel gets its data from a separate admin-only endpoint.

The spec review caught another layer — the `paste` variant of the tagged union was not constructible. `CredentialRecord` from `/credentials/list` doesn't carry a `providerKey` field; the association only exists at paste time in the request payload. We deferred that variant entirely rather than shipping a type the system can never construct.

## The restructuring

![Component restructuring — before and after](images/829-component-restructure.svg)

Three page-level components collapse into one. The admin setup panel — currently embedded inside `provider-status-row` as an inline expansion — gets extracted into a standalone `pages-provider-admin` component that the host app mounts on an admin route. Users never see client IDs or secrets. `identity-profile` sheds its connections and API-keys sections (which were duplicates of the other pages) and keeps only identity info and passkeys.

The `AuthController` already fetches both OAuth connections and static credentials in a single `refresh()` call. The merge logic sits there: construct `ProviderRow[]` from `ProviderConfig[]` (filtering out WebAuthn providers), match credentials by provider, and synthesise rows for free-text provider keys that aren't in the config. Push the merged structure to the new component.

One detail worth noting: `ProviderConfig.configured` uses `!== false` semantics, not `=== true`. The existing code already works this way (via unsafe cast), and changing the default would silently break every provider that doesn't explicitly set the field — they'd all lose their Connect button.

## Where the bugs hid

The implementation was straightforward — the design had already resolved the hard questions. But a fresh-eyes code review after implementation caught two bugs that would have been invisible until a user hit them.

**The secret panel that never appeared.** `AuthController` pushes one-time credential secrets as two separate properties: `newCredential` and `newCredentialSecret`. The old `credential-vault` component expected that shape. The new `pages-credential-management` expects a single combined `createdSecret` property — which `setProp` silently skips because the property name doesn't exist on the element. The secret is created successfully on the backend, the user never sees it, and there's no error. A silent data loss bug in a security-critical flow.

**Dead buttons in the unified view.** `credential-row` gained an `entry` property for the tagged union, with a `renderGenerated()` method that correctly renders Rotate and Revoke buttons. But the click handlers still checked `this.credential` — the old property, which is `null` when the component is driven by `entry`. Every generated credential in the unified view had buttons that did nothing on click. The fix was a `resolveGenerated()` method that checks both sources.

Both bugs passed all existing tests because the tests verified rendering (buttons appear) and legacy-path events (old property works), but no test exercised the new `entry` path for event emission. The review caught them statically; we added tests for both paths before fixing.

## The data flow

![Data flow from AuthController through to rendered components](images/829-data-flow.svg)

`AuthController.refresh()` hits five endpoints in parallel, then `buildProviderRows()` merges the results. OAuth connections are grouped by provider. Static credentials go to a separate platform section. WebAuthn providers are filtered out — they belong to `identity-profile`, not credential management. The merged `ProviderRow[]` is pushed to the component, which renders a `provider-status-row` per provider, each containing `credential-row` elements driven by the tagged union.

The `paste` variant of the tagged union stays deferred until the backend includes `providerKey` in the credential list response. Until then, pasted credentials appear in the platform section as `kind: 'generated'`. That backend change is what unlocks proper provider-scoped paste credential display — a three-variant union instead of two.
