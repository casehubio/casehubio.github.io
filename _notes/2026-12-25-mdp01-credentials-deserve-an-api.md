---
layout: post
title: "Credentials Deserve an API"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [provider-config, credentials, mcp, lifecycle, pages]
---

# Credentials Deserve an API

Provider configuration has been the gap between "connectors exist" and "connectors work." Sixteen connectors across eleven platform SPIs, all sharing credentials through five families — and the only way to configure them was hand-editing `~/.casehub/oauth-providers.json` and hoping the fixture's startup bridge picked them up. No validation, no status feedback, no way to know if your client-secret was stored against `google` or `calendar-google`.

![Provider config API flow](images/provider-config-api-flow.svg)

## The family is the natural unit

The design decision that clarified everything was operating at the family level, not the connector level. Google has one client-id and one client-secret. Those credentials serve calendar-google, email-google, contacts-google, and document-google simultaneously. Storing them per-connector was always wrong — the `credentialKey()` method already mapped connectors to families, but nothing in the API surface exposed that grouping.

`ProviderConfigOperations` makes families first-class. `providerDiscover` returns google, microsoft, twilio, github, truelayer — each with their required fields, console URLs, setup instructions, and member connectors. `providerConfigure` takes a family ID and a map of fields, validates that all required fields are present, stores atomically, fires `CredentialStored`, updates every member connector's status, and runs connectivity checks. One call, one round-trip, all five Google connectors go from UNCONFIGURED to READY.

## Three states, not two

The existing `ConnectorStatus` enum knew READY and UNCONFIGURED. That conflates "credentials present" with "connectivity verified." A Google connector with client-id and client-secret stored is not the same as one that's confirmed it can reach `accounts.google.com`. The provider config API introduces a three-state response: UNCONFIGURED → CONFIGURED → VERIFIED. The distinction lives in the API response, not the enum — keeping the blast radius contained while giving callers the information they actually need.

## What died

`OAuthProviderBridge` — deleted entirely. It read a JSON file at startup, did a camelCase-to-kebab-case mapping, and seeded credentials. That was reasonable bootstrapping; it was never meant to be the permanent solution. The fixture's per-field `PUT /credentials/{field}` and `GET /provider` endpoints are gone too. Three write paths consolidated into one.

The `connection.configure` event handler in `fixture.js` previously called the removed per-field PUT endpoints. It now calls `providerConfigure` with a JSON body — same event, same component, different backend. `PagesProviderAdmin` mounts in a new providers section at the top of the fixture dashboard, fed by `providerDiscover`.

## What's next

The `PagesProviderAdmin` component currently hardcodes client-id and client-secret fields — fine for OAuth families but useless for Twilio (account-sid, auth-token) or Signal (api-url, number). casehubio/casehub-pages#836 makes the component field-driven, rendering whatever the family manifest declares. Once that lands, casehubio/connectors#466 passes the field definitions through — a one-line data mapping change.
