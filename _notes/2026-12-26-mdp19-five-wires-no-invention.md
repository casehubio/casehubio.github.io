---
layout: post
title: "Five Wires, No Invention"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/fsitrading]
tags: [notifications, guardrails, grid-layout, playbook, platform-adoption]
---

# Five Wires, No Invention

The platform audit flagged four operational gaps in fsitrading: notifications without guaranteed delivery, playbooks with no visual progression, no rearrangeable dashboard layout, and no guardrails on the LLM chain. All four had existing platform solutions. The work was wiring, not building.

That distinction matters. The temptation with platform adoption is to redesign along the way — add a subscription engine when a store call works, build a custom grid system instead of importing the DSL, hand-roll a decorator chain instead of letting CDI do the discovery. We did none of that. Five platform components, five wiring tasks, zero new abstractions.

## The notification problem

`FsiIncidentNotifier` observed four CDI events and pushed them through `EventBroadcaster` on WebSocket topics. If a trader's connection dropped during an overnight flash crash, the SLA breach alert vanished. No persistence, no delivery tracking, no retry.

The fix was `NotificationStore.store()` — the platform's JPA-backed notification persistence. Every alert is now a database record before it reaches any transport. The `notification-inbox` widget queries the store; the trader sees the alert whether they were connected at 3 AM or opened the desk at 8 AM.

![Notification pipeline before and after](images/notification-before-after.svg)

One thing we deliberately skipped: the platform's subscription engine and delivery tier system. The subscription engine is the right long-term answer — it handles digest batching for rapid-fire market events and per-user targeting through subscription rules. But the CDI observers already know exactly what notification to create. Using `NotificationStore` directly gets guaranteed delivery now; the subscription engine can be layered on when per-user targeting or digest windows are needed.

## Guardrails via auto-discovery

The platform's `RouterBeans.routingChatModel()` assembles a full decorator chain automatically — input guardrails, reflex model, output guardrails, gating, timeout, observability, routing. Any CDI bean implementing `InputGuardrail` or `OutputGuardrail` is auto-discovered and wired in. No manual chain assembly.

![ChatModel decorator chain](images/guardrail-chain.svg)

`FsiInputGuardrail` validates an instrument allowlist and rejects prompts attempting to override risk parameters. `FsiOutputGuardrail` validates that LLM-suggested position sizes stay within configured limits. Both are `@ApplicationScoped` beans with rules from `@ConfigProperty` — the instrument allowlist and position size maximum live in `application.properties`.

The interesting constraint was the output guardrail's regex. The initial pattern matched any number after "buy" or "sell" — which meant "Buy at $1500 for 100 shares" flagged 1500 as the position size, not 100. The fix was requiring a quantity unit: `(\d[\d,]*)\s+(shares|units|lots)`. Prices don't carry units; quantities do.

Price deviation checking — rejecting LLM-generated price targets outside a configured band around the current market — is scoped out for now. It needs access to live market prices, which makes it a different kind of guardrail than a regex over text.

## Grid layout: two lines of code

The grid adoption was the simplest change in the branch. Both pages already used `dockWorkbench()` with static centre content. Converting to a rearrangeable grid was two calls:

```typescript
centre: [grid(12,
  at(0, 0, 7, 5, dataTable({ lookup: lookup("positions") })),
  at(7, 0, 5, 5, heatmapChart({ lookup: lookup("heatmap") })),
)],
```

The `grid()` and `at()` functions are already in `pages-ui` — no new dependency. Layout persistence was already wired via `createRestLayoutStore`. Drag-and-drop, resize handles, and compaction come from the platform's grid builder UI. The dock tool windows stay as-is; the grid owns only the centre content area.

## Playbook visibility

Five YAML playbooks existed with no visual UI. The `pages-step-viewer` and `pages-step-wizard` packages were sitting in `.casehub-packages` waiting to be imported. Now the step-viewer is a right dock panel in the Ops Centre (alongside approvals and work items), and the step-wizard is a bottom dock panel (alongside SLA policy and compliance). The notification inbox — already defined but hidden by default — is now `defaultOpen: true` in the Ops Centre and added to the Trading Desk.

## MemoryEmitter

`EvaluationResource.emitMemory()` called `CaseMemoryStore.store()` with a manual try/catch that swallowed all exceptions. `MemoryEmitterCore.emit()` does the same thing but correctly — it swallows non-security exceptions and lets `SecurityException` propagate. The arena run still catches `SecurityException` at the call site, because a tenant mismatch in the memory layer shouldn't crash the whole evaluation pipeline.

The interesting discovery here: `MemoryEmitterCore` lives in `casehub-neocortex-memory-core`, which was a transitive dependency at `runtime` scope. Using it in production source code required bumping to `compile` scope — a one-line pom change with an outsized blast radius if you get it wrong.

## What this opens

The notification pipeline is the most consequential change. With guaranteed delivery, overnight SLA breach alerts reach the trader regardless of connection state — a MiFID II RTS 6 requirement. The subscription engine and digest batching (#84) can be layered on without changing the observer's interface. The guardrails provide the first safety boundary on the LLM chain, with a natural upgrade path to risk-policy-derived rules when Epic 5 lands. The grid layout gives traders runtime control over their dashboard — the first step toward a fully customisable trading desk.
