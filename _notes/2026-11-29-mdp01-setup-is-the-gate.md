---
layout: post
title: "Setup Is the Gate"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [lifecycle, setup, auto-trigger, cdi-events, observer-pattern]
series: issue-379-webhook-auto-registration
---

# Setup Is the Gate

The previous session wired `connectorSetup()` to `PlaybookRunnerCore` — the manual path works. Telegram's webhook playbook, Signal's registration playbook, they both execute through the executor. But nothing triggers them when credentials arrive. An LLM agent stores a Telegram bot token, the credential facade records it, and the connector sits at UNCONFIGURED waiting for someone to call `connectorSetup()` by hand.

The obvious fix is a CDI event on credential storage. `CredentialFormService.submitCredentials()` fires `CredentialStored`, an async observer picks it up, the executor runs. That's the auto-trigger.

The interesting question is what happens after setup succeeds.

## Runtime Components Don't Know About Readiness

Four connectors need post-setup activation: Telegram registers its webhook (already handled by the playbook), Signal needs its WebSocket started, Gmail needs per-user Pub/Sub watches registered, Discord needs slash commands pushed to the API. Three of these are handled by runtime components that know nothing about the connector lifecycle — `InboundConnectorService` starts all pull connectors at boot regardless of status, `GmailWatchManager` gates only on a config property, `CommandService` registers commands eagerly in its constructor.

The design decision: setup playbooks handle one-time platform registration. They prove the connector CAN work, then mark it READY. Runtime components observe READY and activate.

This separates concerns cleanly. The setup playbook validates credentials and registers webhooks. The runtime component owns the ongoing lifecycle — reconnection, renewal, re-registration. The event is the boundary.

![Auto-trigger flow — credential storage through runtime activation](images/auto-trigger-flow.svg)

## The Race Condition That Breaks Everything

The first implementation attempt had a show-stopping bug. `submitCredentials()` calls `registry.updateStatusByCredentialKey()` synchronously before firing the async event. For Telegram, the trace looks like:

1. Store bot-token
2. `updateStatusByCredentialKey("telegram")` → all required fields present → status becomes **READY**
3. Fire `CredentialStored("telegram")` async
4. Observer calls `executor.execute("telegram", false, false)`
5. Executor checks: status == READY && !force → **skip** → returns "already configured"
6. Webhook never registered

The credential-based status recomputation races the event. By the time the auto-trigger runs, the connector is already READY — the executor's idempotency guard rejects it because it looks like setup already completed.

The fix: remove `updateStatusByCredentialKey()` from both `submitCredentials()` and `exchangeCode()`. Credential storage fires the event and nothing else. The auto-trigger is the sole owner of credential-triggered status transitions. At boot, `updateStatus()` still works for initial status computation during manifest loading — the semantic separation is clean.

## SETTING_UP — Solving Two Problems at Once

A `SETTING_UP` status was needed for concurrent exclusion — two credential stores for the same connector shouldn't launch two playbooks. But it also solves observability. Without it, an agent polling `connectorStatus()` during Signal's 120-second SMS verification sees UNCONFIGURED the entire time. No difference between "setup hasn't started" and "setup is in progress, wait." `SETTING_UP` makes the state machine honest.

`updateStatus()` skips connectors in `SETTING_UP` state. This prevents the credential-based recomputation from stomping on a running playbook's status — the playbook owns the transition, not the credential checker.

## What's Next

Three of eleven implementation tasks are done — the foundation layer. `ConnectorStatus` has `SETTING_UP`, `ConnectorRegistry` can look up connectors by credential key, and both credential storage paths fire events instead of computing status directly. The next session wires the executor's `SETTING_UP` guard and event firing, builds the three runtime activation observers, and writes the Discord and Gmail setup playbooks.

A broader piece surfaced during the brainstorm: command dispatch. `CommandService` in `chat-spi` is one of twenty instances across casehub of the same pattern — a `Map<String, Handler>` with CDI discovery and name-based dispatch. Every repo reimplements it. I filed an epic in platform (casehubio/platform#1016) for a generic `Handler<C,R>` registry — `NamedHandlerRegistry`, `ScopedHandlerRegistry`, and `MatchingHandlerRegistry` covering all three dispatch strategies. Nine child issues across nine repos. The first migration is `CommandService`, delivered as part of this branch.
