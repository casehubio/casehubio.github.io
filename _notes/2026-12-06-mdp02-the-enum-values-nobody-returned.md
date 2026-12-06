---
layout: post
title: "The Enum Values Nobody Returned"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [wizard, credentials, connectivity, decorator-pattern, goal-graph]
---

# The Enum Values Nobody Returned

`CredentialSource` had five values: `CREDENTIAL_STORE`, `CONFIG`, `ENVIRONMENT`, `SERVICE_CONNECTION`, and `NONE`. Both implementations returned exactly two of them. `CREDENTIAL_STORE` if the YAML file had it, `NONE` if not. The other three were aspirational — declared in the enum, never produced by any code path.

This is the kind of gap that's invisible until a user hits it. Signal's setup wizard asked for the `api-url` field even though Quarkus config already had `casehub.signal.api-url` set to `http://localhost:7583`. The facade didn't know to look there.

## The Decorator That Filled the Gap

The fix is a `ConfigAwareCredentialFacade` that wraps the existing `PersistentCredentialFacade` and adds two fallback layers: `System.getenv()` for environment variables, and a pluggable config lookup function for SmallRye Config. The convention is mechanical — `casehub.<provider>.<field>` for config keys, `CASEHUB_<PROVIDER>_<FIELD>` for env vars.

![Credential resolution chain](images/credential-resolution-chain.svg)

One design constraint shaped the implementation: `connectors-api` is a pure API module with no MicroProfile Config dependency. The config lookup comes in as a `Function<String, Optional<String>>` — the actual `ConfigProvider.getConfig()` call happens in `DefaultFacadeCreator` in the deployment module. The facade stays testable without a Quarkus container. The existing `PersistentCredentialFacade` and `InMemoryCredentialFacade` are untouched — the decorator wraps them, it doesn't modify them.

## Connectivity as a Goal

Knowing a credential value exists is only half the question. Signal's `api-url` resolves to `http://localhost:7583` from config — but is anything actually listening there?

The goal chain already modelled sequential gates: capabilities, credentials, setup-playbook, ready. We added a `connectivity` goal between credentials and setup-playbook. When credentials are satisfied, it interpolates the manifest's health endpoint template, hits the resolved URL with `HttpHelper.CLIENT`, and gates advancement on a 2xx response.

![Goal chain with connectivity](images/goal-chain-connectivity.svg)

The health endpoint templates use two interpolation syntaxes that needed handling. Signal uses config expressions: `${casehub.signal.api-url:http://localhost:7583}/api/v1/rpc`. Telegram uses field references: `{api-url}/bot{bot-token}/getMe`. `ConnectivityChecker` resolves both — field placeholders first, then config expressions — and reports `connected`, `unreachable`, `timeout`, or `error` with a `retryable` flag.

One thing Claude caught during review: the connectivity check ran twice per `connectorSetupStatus()` call — once to determine the goal status, once to build the active content. On a timeout, that's 20 seconds of blocking on a query thread. Caching the result in a local variable was the obvious fix, but it's the kind of duplication that's easy to miss when the two call sites are 120 lines apart.

## What the Wizard Shows Now

Pre-configured fields render as disabled inputs with a source badge — "from config" or "from environment". The user sees what was resolved and from where, can verify it's correct, but can't edit it inline. Fields that genuinely need input remain active. When all fields are pre-configured, the button changes from "Save credentials" to "Continue."

The connectivity check renders as a simple status display — green checkmark or red error with a retry button. Failed checks block advancement. The retry re-fetches the setup graph, which re-runs the check server-side.

Signal's manifest now marks `api-url` as `required: false` with an explicit default, matching the Telegram pattern. Infrastructure URLs aren't credentials — they're deployment config that happens to be consumed through the same field mechanism.