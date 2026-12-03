---
layout: post
title: "Build it and they will come — a goal-progress component for setup flows"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [lit, web-components, ui, goal-progress, setup-flow]
---

# Build it and they will come — a goal-progress component for setup flows

Domain applications keep reinventing the same UI: a sidebar showing where the user is in a multi-step setup, with a main area rendering whatever the current step needs. Connector setup has it. Onboarding flows have it. Pipeline configuration will need it. I wanted a single component that any of these could reach for — and that an LLM composing a page layout would naturally discover.

The result is `pages-goal-progress`, a new package in `packages/pages-goal-progress/`.

## The design bet: discoverability over configurability

The key decision was making this a single compound element rather than splitting it into separate breadcrumb and content components. One tag, one import, one mental model. An LLM scanning available components sees `<pages-goal-progress>` and understands immediately what it does — a split into `<pages-goal-breadcrumb>` plus `<pages-goal-content>` would require understanding how the two relate before composing anything.

The trade-off is layout flexibility. The sidebar is always on the left, always 220px wide (overridable via `--pages-goal-sidebar-width`). If someone wants the breadcrumb at the top or in a drawer, they can't do it without extracting the sub-component. I think that's the right trade-off for now — the vertical sidebar is the natural layout for this pattern, and extraction is a future option that doesn't require redesigning the API.

## Data contract

The data contract is deliberately minimal:

```typescript
type GoalStatus = 'satisfied' | 'active' | 'pending' | 'blocked';

interface GoalNode {
  id: string;
  label: string;
  status: GoalStatus;
  description?: string;
}
```

A linear array of `GoalNode` objects — ordering implies the dependency chain. No `options` array, no parent/child references, no built-in form rendering. The component renders the breadcrumb sidebar and a `<slot>` for content; the consumer decides what goes in the content area. This keeps it genuinely domain-agnostic. A connector setup and an onboarding flow look completely different in their content, but the navigation chrome is identical.

The component is fully controlled: the consumer owns `selectedGoalId` as a property and updates it in response to `goal:selected` events. No internal state management to fight with.

![Component architecture](images/goal-progress-architecture.svg)

## What the code review caught

Claude's review flagged that the breadcrumb items were using `<div role="button">` instead of native `<button>` elements. The `RovingTabindexMixin` handles arrow-key navigation between items, but Enter/Space activation — which the spec requires — doesn't come for free on a `<div>`. A native `<button>` gives you that automatically. The fix was straightforward: swap to `<button>` with `all: unset` to strip default button styling. One line of HTML, one line of CSS, and keyboard activation works without a manual keydown handler.

The review also caught a stale-state bug: if the consumer replaces the `goals` array with one that doesn't contain the previously selected ID, the component would render with nothing highlighted. Now it falls back to the first active goal when the selected ID no longer exists in the array.

## What comes next

The first real consumer will be casehubio/connectors#399 — connector setup. That integration will be the test of whether the data contract holds up in practice. I deliberately left room for a future `dependsOn?: string[]` property on `GoalNode` for DAG-shaped goal chains, but I'm not building for it until there's a concrete use case. Linear chains cover everything I can see right now.
