---
layout: post
title: "The Test the Method Call Missed"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [testing, lit, happy-dom, shadow-dom, vitest, goal-resolution, desiredstate]
---

# The Test the Method Call Missed

The setup wizard shipped with 21 tests. Every one passed. Every one was lying — not about correctness, but about coverage. They called methods directly on class instances: `el._drillInto('twilio')`, `el._handleManualSubmit(...)`, then asserted internal state. The state machine was verified. The DOM was not.

The gap showed up during manual testing on #404. Shadow DOM event propagation bugs — `composed: true` missing on a custom event, `stopPropagation` not wired on an inline form, a provider pill that wouldn't respond to clicks because the template gated rendering on `prompt-field` instead of any available candidate. Each bug was invisible to the method-call tests because those tests never rendered anything.

## happy-dom Closes the Gap

We added `happy-dom` as vitest's DOM environment. One `vitest.config.ts`, one `npm install`. The existing tests kept passing — they don't depend on Node's lack of DOM; they just never used one.

The rendering tests do what the method-call tests cannot: create an element, append it to `document.body`, wait for `updateComplete`, then query the shadow root.

```typescript
async function renderCredentialForm(fields: FormField[]) {
  const el = new SetupCredentialForm();
  el.fields = fields;
  document.body.appendChild(el);
  await el.updateComplete;
  return el;
}
```

From here, the assertions hit real DOM state. Does the form actually produce a `credential-submit` event with the right `detail` shape when you submit it? Is `event.composed === true` so it crosses the shadow boundary? Does `resetSubmitting()` actually re-enable the button in the rendered output, not just flip a boolean?

![Two testing layers for Lit components](images/test-layers-shadow-dom.svg)

The candidate list tests caught something the method-call tests structurally cannot: that clicking a READY provider pill dispatches `provider-ready` with the correct `{ goalName, connectorId }` detail through the shadow DOM. The method-call test for this called `_handleProviderReady` directly — it verified the wizard's reaction but never verified that the event actually fires from a click.

## The Goal Resolution Store Doesn't Belong Here

The other half of this session was brainstorming #407 — separating goal resolution intent from credential storage. The `GoalStateEvaluator` in `McpServerBeans` checks whether a `field-present` probe passes by looking in `PersistentCredentialFacade`. When I stored `number=via:numbrrs` in one session, the next session saw it and treated the goal as already satisfied. The user never chose anything — a stale credential was doing the choosing for them.

The issue originally proposed a `GoalResolutionStore` SPI inside connectors. But the question that stopped us was straightforward: is resolution tracking really a connector concern, or a goal framework concern?

It's a goal framework concern. `GoalRegistry`, `GoalStateEvaluator`, `GoalDefinition` — they all live in `casehub-desiredstate-goal-api`. Any system using goal-based setup would need to record resolution intent, not just this wizard. The SPI belongs alongside the other goal primitives.

![Where GoalResolutionStore belongs](images/goal-resolution-store-placement.svg)

Scoping turned out to be orthogonal too. The issue said "user-scoped," but that's a decorator problem, not a storage contract problem. The SPI is `store(goalId, Resolution)` / `resolve(goalId)` / `clear(goalId)` — no `userId` parameter. Whether resolutions are scoped per-user, per-tenant, or system-wide is a wrapper concern that the store doesn't need to know about.

We filed `casehubio/casehub-desiredstate#278` for the SPI and re-scoped #407 as cross-repo M/Med work. The connectors side wires the evaluator to the resolution store after the SPI lands in desiredstate.

The accidental coupling in `field-present` between infrastructure credentials and user intent is a good reminder: when two concerns share a store, you've conflated them. The fix isn't adding a flag to distinguish them — it's giving them separate stores with separate lifecycles.
