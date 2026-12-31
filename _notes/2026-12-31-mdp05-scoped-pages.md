---
layout: post
title: "Scoped Pages"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [architecture, admin-ui, dag, scoping]
series: issue-481-unified-connector-dag
---

# Scoped Pages

The admin dashboard had two hardcoded tabs: "Admin" and "Credentials." One showed provider family cards with credential forms. The other showed a flat list of connector credentials. Two views of the same data, split by an arbitrary line that no longer existed in the data model.

After unifying providers and connectors into a single DAG node type (#481), those two tabs were an artifact. Everything is a connector now. The question was: what's the natural demarcation for the UI?

## Platform Is the Boundary

The answer turned out to be the `platform` field on the connector manifest. Connectors with a platform (`chat`, `calendar`, `email`, `voice`, `mobile`) are integrations — they're what the application actually uses. Connectors without a platform are infrastructure — they exist to provide credentials, resources, and capabilities to other connectors.

![Scoped pages demarcation](images/2026-12-31-scoped-pages-demarcation.svg)

That maps cleanly to two pages:

- **Infrastructure** shows connectors that produce resources for others: Google (OAuth credentials), Numbrrs (phone numbers), GitHub (API tokens). Expand a card to configure credentials, see resources, check console links.
- **Integrations** shows connectors that consume those resources: Signal (uses a phone number), Gmail calendar (uses Google OAuth), Slack (uses a bot token). Click "Connect" to walk the setup wizard.

The "+" button on either page shows all unconfigured connectors. Where a connector lands after setup is determined by its manifest, not by which page you happened to be on when you added it.

## Dual-Role Connectors

One wrinkle: some connectors have both a platform and provider characteristics. Twilio has `platform: mobile` but also has a console URL and credential fields that other connectors depend on. The filter handles this: if a connector has provider markers (console URL, consent strategy, or flow declarations), it shows on the infrastructure page regardless of its platform.

This is the right call. Twilio exists primarily to be configured by an admin so that downstream connectors can use its SMS capability. That it also happens to implement MobilePlatform is secondary.

## What Didn't Change

The setup wizard, credential management components, and provider admin cards all stayed exactly as they were. The data model was already correct after #481. The only changes were:

1. `discoverProviders()` broadened its filter from a root-provider heuristic to `platform == null || has provider markers`
2. `fixture.js` renamed its view modes and filtered `buildProviderRows()` by platform

The hardest part was finding the right demarcation. The implementation was straightforward once we had it.
