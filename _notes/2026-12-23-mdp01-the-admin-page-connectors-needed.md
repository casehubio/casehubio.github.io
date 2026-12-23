---
layout: post
title: "The Admin Page Connectors Needed"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [fixture, pages, oauth, credentials, quarkus]
---

# The Admin Page Connectors Needed

Sixteen connectors across eleven platform SPIs, and no way to see which ones are configured. The MCP server exposes them as tools but there's no dashboard — no place to check status, enter credentials, or verify that a provider is actually working. That's what the connector test fixture fixes.

![Fixture architecture](images/fixture-architecture.svg)

## Two layers, not one

The interesting constraint surfaced early: provider configuration and user credentials are fundamentally different things. A Google OAuth provider is an admin concern — one client-id and client-secret shared across all users. The OAuth tokens beneath it are per-user, isolated by `actorId`, and there can be several per provider ("Work Gmail", "Personal Gmail"). The `ProviderCredentialFacade` doesn't know about either layer directly — it resolves credentials by key, and the `ConnectorRegistry` checks required fields against what it finds.

This split matters for the UI. A provider row shows whether the OAuth app is configured and offers a setup panel (console URL, redirect URI, client-id/secret). Beneath it, a credential list shows what accounts are connected — empty for a new user, populated after they click Connect. Pages already had components for both: `pages-provider-status-row` for the admin layer, `pages-credential-row` for the per-user layer. The fixture reuses them.

## What fell out of the build

The `FamilyManifestLoader` couldn't scan JARs. It only looked at `file:` protocol URLs, so when `connectors-api` was a JAR dependency, all family manifests (google.yaml, microsoft.yaml, github.yaml) disappeared. Without family manifests, connectors had no required auth fields, `requiredFieldNames()` returned empty, and everything showed READY regardless of credentials. The fix mirrors what `ConnectorManifestLoader` already does — scan `jar:` entries alongside `file:` directories.

A related null-safety gap: `auth.fields()` could be null even when `auth()` wasn't, because the family manifest enrichment hadn't run. Three call sites in `ConnectorLifecycleOperations` assumed non-null fields after checking auth — all three needed the guard.

The credential key mismatch was subtler. `FixtureResource.storeCredential` stored under the connector id (`email-google`), but `ConnectorRegistry.updateStatus` checks under `credentialKey()` which returns the family name (`google`). Credential goes in, status check can't find it. Claude caught this during code review — the `resolveManifest` fallback now accepts both connector IDs and family names.

## The OAuth provider bridge

Existing providers live in `~/.casehub/oauth-providers.json` — Google, GitHub, Discord, Slack, each with clientId, clientSecret, and redirectUri. The fixture's `OAuthProviderBridge` reads this file at startup and seeds the credentials into the `ProviderCredentialFacade` using the manifest field names (camelCase to kebab-case mapping). The status checks then find them naturally.

What's not wired yet: per-user credential flows. The fixture uses a `MockCurrentPrincipal` where it needs real dev mode authentication. Once that's in place (#459), "+ OAuth" in the provider row starts a consent flow, "+ Token" pastes an API key, and the credential list populates under the authenticated user's actorId. The platform's credential SPIs enforce isolation — every query requires actorId, and there's no cross-user listing by design.

## What it looks like

The dashboard shows all sixteen connectors as cards with status badges. Connectors with configured providers (Google family, GitHub, Discord) show Ready. Unconfigured ones (Microsoft, Twilio, Numbrrs) show Setup. Click a card and the detail panel opens with the Pages provider-status-row, a goal step list showing the connector's readiness chain, and a data panel for proof-of-life queries.

The Pages components are bundled via esbuild from the Pages repo — a single 1.1MB ES module that includes Lit, the auth primitives, and the status-step-list. For a dev-only fixture, the size is acceptable. The bundle is a snapshot; a build pipeline would generate it fresh.
