---
layout: post
title: "When OAuth Isn't the Answer: A Provisioning Flow SPI"
date: 2026-12-22
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [authn, spi, sealed-interfaces, signal, provisioning]
---

# When OAuth Isn't the Answer: A Provisioning Flow SPI

The platform had two ways for a user to connect an external service: an OAuth dance, or a static credential the user pastes into a form. Signal doesn't fit either pattern. Its device-linking flow generates a QR code, the user scans it with their phone, and the platform polls until the Signal server confirms the link. The credential isn't something the user has — it's the result of a protocol exchange.

Matrix device verification works the same way. So does WhatsApp Business API linking. The pattern is general: multi-step, interactive, with the platform orchestrating and the external service confirming.

## The step model

The core design question was how to represent steps in a way that's type-safe for known patterns but extensible for connectors with novel flows. I looked at how Plaid Link handles this — they use enumerated view types for rendering (the UI knows what to draw) but a flexible graph model for flow structure (the backend decides the sequence). AWS Step Functions takes a similar approach: eight fixed state types, but what a Task does is open-ended.

Java 21's sealed interfaces give us exactly this split. Four platform-defined record types that the UI can exhaustively switch on, plus a `non-sealed` escape hatch for connector-defined steps the platform doesn't know about yet:

![ProvisioningStep type hierarchy](images/provisioning-step-hierarchy.svg)

`DisplayChallenge` renders a QR code or verification code. `CollectInput` gathers form fields (reusing the existing `CredentialField` type). `AwaitResponse` shows a spinner while the platform polls. `Complete` is terminal — the connection data gets stored. `CustomStep` carries a type string and JSON schema for anything that doesn't fit the four known types. When a custom step proves common enough, it graduates to a proper sealed record — the pressure is intentional.

## The orchestrator

The flow lifecycle follows the same pattern as `AuthenticationRouterCore`: an interface in `platform-api`, a core implementation in `authn-core`, a NoOp `@DefaultBean` in `platform/`. Connectors implement `ProvisioningFlowProvider` with two methods — `initiate` returns the first step, `advance` returns the next one or `Complete`.

![Provisioning flow lifecycle](images/provisioning-flow-lifecycle.svg)

The orchestrator manages flow state through `FlowStateStore` — deliberately not `ChallengeStore`, because challenge store's `consume()` is destructive (it deletes after read). Multi-step flows need to read state between steps without destroying it. A separate `ProvisioningConnectionStore` holds the result once the flow completes.

Security lives in the orchestrator, not the provider. Flow IDs are `UUID.randomUUID()` (122 bits of cryptographic entropy). Every `advance()` call verifies both `actorId` and `tenancyId` against the stored flow record — defence in depth beyond the random ID. If a provider throws, the orchestrator cleans up the flow state before re-throwing.

## The naming pivot

The spec review caught something I'd have shipped incorrectly: `registration-api`, `registration-core`, and `registration-spring` already exist in this repo for user account registration (sign-up, email verification, password reset). Calling the new types `Registration*` would have created real confusion for anyone working across both domains. Everything was renamed to `Provisioning*` before a single line was implemented — the kind of collision that only surfaces when someone actually checks the existing module list.

## What it opens up

The `signal-cli` connector can now appear in provider discovery and guide the user through device linking without special-casing. Any connector that needs a multi-step setup flow — scan a QR code, enter a verification code, approve a device link — implements `ProvisioningFlowProvider` and the platform handles the rest: state management, expiry, tenancy isolation, connection storage.

`CALLBACK` as a poll strategy is tracked but not implemented — it needs a webhook delivery mechanism that doesn't exist yet. For now, polling is the only supported pattern.
