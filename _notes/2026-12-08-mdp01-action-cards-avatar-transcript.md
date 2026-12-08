---
layout: post
title: "Action Cards: Rich Components Inside the Conversation"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [avatar, conversation, registry, web-components, action-cards]
---

# Action Cards: Rich Components Inside the Conversation

The avatar transcript was a text-only surface. An agent calls `life/tasks/create`, the user sees `{"id": 42}`. An approval gate fires, the user sees a JSON blob. The domain components that render these things beautifully — `agency-work-item-detail`, `agency-approval-gate`, `commitment-range-bar` — existed, but only as standalone panels. The conversation couldn't use them.

Action cards fix that. When an agent creates a task, starts a case, or triggers an approval gate, the transcript renders the actual domain component inline — interactive, with full ARIA, in the conversation flow.

![Action card architecture](images/action-card-architecture.svg)

## The Registry Pattern

The design decision that shaped everything else was content-type mapping over tool-name mapping. Tool names are volatile — `life/tasks/create` could become `life/work-items/create` in a refactor. But `work-item` as a domain concept is stable. Multiple tools produce work items. The registry maps the concept, not the source.

```typescript
registerActionCard('work-item', (ctx) =>
  html`<agency-work-item-detail .data=${ctx.cardData}></agency-work-item-detail>`
);
```

Four built-in card types ship with the avatar package: `work-item`, `approval-gate`, `commitment`, `gdpr-erasure`. Apps register custom types at bootstrap — the same pattern as `routingRendererRegistry` in agent-viewer, where the registry lives alongside its consumer component.

Error-on-duplicate was a deliberate choice for the registration API. `registerActionCard` throws if a renderer already exists for that card type. Silent last-wins (the pattern in `routingRendererRegistry`) is fine for a single-module registry, but action cards span multiple apps. App B unknowingly replacing app A's card renderer is a hard-to-debug rendering bug. `replaceActionCard` exists for intentional overrides — the intent has to be explicit.

## What the Review Caught

Claude's decision review reversed two of my original recommendations, and both reversals were correct.

I'd proposed extending `ToolCallTurn` with optional `cardType`/`cardData` fields — keeping it on the existing type. The review pointed out that action cards aren't always tool results. An agent might proactively surface a trust alert or a work item without any tool call. `ConfirmationTurn` already set the precedent for separate union members. So `ActionCardTurn` became its own type, with optional `sourceToolCall` for provenance when the card did originate from a tool.

I'd also proposed putting the registry in `mosaic-core`, claiming it followed the `registerStatus` pattern. The review checked the actual code — mosaic-core *re-exports* `registerStatus` from `pages-ui-components`. It doesn't own the registry. And mosaic-core has zero `TemplateResult` dependency. The correct precedent was `routingRendererRegistry`, which lives alongside routing-strategy-view.ts. So the registry moved to the avatar package.

## The Container

`<action-card-container>` wraps every rendered card with consistent chrome — border, optional tool-name header, `role="article"`, `tabindex="-1"`. The tabindex is important: action cards are focusable on click but excluded from the natural tab order, so the chat input stays primary. New cards rendering into view don't steal keyboard focus.

The fallback path matters too. When `lookupActionCard` returns `undefined` for an unregistered card type, the container renders a collapsed JSON view with the card type as a label. No silent data loss — the user always sees something.

An IntersectionObserver tracks card viewport visibility. The `maxActiveCards` property (default 10) is infrastructure for future suspend/resume behaviour — in a long conversation, cards scrolled off-screen could have their lifecycle suspended to prevent O(n) timer accumulation. That behaviour isn't implemented yet. The observer and the property are the hooks.

## What This Opens Up

The registry is the interesting part long-term. Right now it ships four built-in domain cards. But any CaseHub app can register its own types at bootstrap — a clinical trial app registering `trial-status` cards, a trading app registering `position-summary` cards. The transcript becomes a surface that any domain can project into, without the avatar package knowing anything about those domains.
