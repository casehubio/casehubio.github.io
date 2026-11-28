---
layout: post
title: "Closing the Setup Gap"
date: 2026-11-28
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [lifecycle, setup, playbooks, signal, telegram]
---

# Closing the Setup Gap

The connector lifecycle infrastructure has been accumulating pieces since Phase 1 of the epic. Manifests declare a `setup-playbook` path. `DependencyResolver` resolves `requires` against `provides`. `RequireCapabilityPlugin` finds the first READY provider at step execution time. `PlaybookRunnerCore` can execute any YAML playbook. Signal's registration playbook — health check, trigger SMS, poll for verification code, confirm — has worked standalone for weeks.

But `connectorSetup()` never ran any of it. The MCP tool checked whether credential fields were present and returned. The playbook reference was a dead pointer.

## What Was Missing

Not an abstraction — the abstractions already existed. What was missing was the fifteen lines of orchestration that connect `connectorSetup()` to `PlaybookRunnerCore.run()`, plus the surrounding ceremony: idempotency guards, variable assembly, and status reporting with enough detail to diagnose what went wrong.

We built `ConnectorSetupExecutor` as a CDI service in the `graphql` module. It handles the full lifecycle:

1. **Idempotency** — if a connector is READY and no `force` flag is set, it returns immediately. Signal re-registration is destructive (new identity, breaks existing groups), so the guard matters.
2. **Credential validation** — checks required fields before attempting anything expensive.
3. **Variable assembly** — three sources in priority order: credential store, manifest defaults, environment config. Telegram's `api-url` defaults to `https://api.telegram.org` from the manifest; `webhook-base-url` comes from environment config. No new manifest syntax needed.
4. **Playbook execution** — delegates to `PlaybookRunnerCore.run()` with the assembled vars.
5. **Status update** — READY on success, ERROR with detail on failure. Not UNCONFIGURED — a connector with valid credentials that fails registration is in a different state from one that was never configured.

![connectorSetup() execution flow](images/setup-playbook-execution-flow.svg)

## Two Decisions the Review Caught

I'd originally planned for `ConnectorSetupExecutor` to pre-resolve provider dependencies before running the playbook — ask `DependencyResolver` which SMS provider is available, inject the provider ID into the playbook context. Claude caught during the decision review that `RequireCapabilityPlugin` already does this at step execution time. The signal playbook's second step is `require-capability: sms [receive]`, which finds the first READY provider and injects `{provider}` into the playbook context. Pre-resolution would have been redundant — and weaker, because the provider state could change between resolution and execution.

The fix was a one-line playbook change: `provider: numbrrs` became `provider: "{provider}"`. The variable is populated by the step that runs immediately before it.

The second catch was module placement. I'd put the executor in `connectors-api` alongside `ConnectorRegistry` and `DependencyResolver`. Claude pointed out that `connectors-api` is framework-neutral — zero CDI dependencies, used by both Quarkus and Spring consumers. Pulling in `PlaybookRunnerCore` would have violated that boundary. The `graphql` module already had the dependency and already contained `ConnectorLifecycleOperations`. That's where it belongs.

## The ERROR State Gap

`ConnectorRegistry` previously had no way to set an arbitrary status. `updateStatus()` recomputes from credential presence — it answers "are the fields filled in?", not "did the setup succeed?". We added `setStatus(id, status, errorDetail)` and an `errorDetail` field on `RegisteredConnector`. When a playbook fails, the connector moves to ERROR with the specific failure reason — "SMS verification timed out after 120s" rather than a boolean false.

This also means `connectorStatus()` can tell an agent why setup failed without re-running it. The error persists until the next attempt succeeds or a credential re-check resets it.

## What This Opens Up

`connectorSetup()` now works for any connector with a `setup-playbook` in its manifest. Telegram webhook registration, Signal phone verification, and any future connector that needs post-credential setup steps — they all go through the same path. The next item in the queue (#379, webhook-auto-registration) can build on this directly: Telegram's webhook playbook already works through the executor; the work is making it trigger automatically when credentials are first stored.
