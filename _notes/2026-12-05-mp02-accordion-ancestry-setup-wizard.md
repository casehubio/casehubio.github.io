---
layout: post
title: "Accordion Ancestry: Showing Depth Without Breadth"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [setup, ux, design, goals, dependency-resolution, accordion]
series: issue-404-setup-wizard-ux-dependency
---

# Accordion Ancestry: Showing Depth Without Breadth

[Previously](2026-12-05-mp01-backward-chaining-meets-the-browser.md), the setup wizard worked end-to-end — backward chaining discovers Signal's phone number requirement, resolves it to Numbrrs and Twilio, interactive forms submit and redirect. But the UI composition was poor. Three disconnected elements: a horizontal step list stretched across full width, a vertical sidebar showing the child connector's goals, and a card with "required by signal setup" tacked on. No cohesion.

The problem gets worse at depth. Signal needs SMS. SMS needs Numbrrs. If Numbrrs needed an API gateway, the flat horizontal bar shows eight segments with no nesting information. "Gateway" is active and the user has no idea why.

## The Core Tension

Setup wizard patterns from PatternFly, NNG, and Microsoft all assume a single process with optional branching. What we have is different: configuring connector A requires configuring connector B, which is itself a full wizard with its own goal chain. It's not a sub-step within a wizard — it's a jump to a different wizard, then a return.

The existing patterns don't cover this:

- **Flat segmented bar** — attractive but loses nesting at depth 3+. Every step looks equal.
- **Breadcrumb trail** — shows the path but not the graph shape. Clicking "Signal" doesn't tell you what Signal depends on.
- **Tree sidebar** — [issue #399](https://github.com/casehubio/connectors/issues/399) already established that tree visualisation is overengineered. The UI should be linear per connector.

![Accordion ancestry — collapsed rows show depth, expanded node shows breadth](images/accordion-ancestry.svg)

## Depth Without Breadth

The pattern that emerged: **accordion ancestry**. Only the active connector is expanded, showing its goal sidebar and content (forms, candidate cards). Every ancestor in the dependency chain stacks above as a collapsed row — connector name, status, and dependency badges.

The collapsed row is the key insight. It shows *what* this connector depends on (small pills: `Numbrrs ✓ → Gateway`) without showing *how* each was configured. Click any ancestor to expand it; everything below collapses. At depth 4, that's three compact rows (~120px) of ancestor context above the active content.

The dependency badges are what differentiate this from a simple breadcrumb. A breadcrumb says "you came from here." A badge trail says "this thing uses these other things, and here's their status." You see the graph shape at a glance — which dependencies are satisfied, which are blocking — without expanding anything.

## Composing What Exists

The decision review caught something I missed: `pages-goal-progress` already exists in the pages library. It's a Lit component with a goal sidebar + content slot, mapping `GoalNode` status to step variants exactly like the backend `SetupStatusResult.GoalNode`. It handles single-connector goal progress — sidebar on the left, content on the right, auto-selection of the active goal.

The accordion wizard doesn't replace it. It *composes* it. Each connector in the chain gets a `pages-goal-progress` instance; the accordion controller manages which one is expanded. The new code is just the orchestration layer — collapsed rows, expand/collapse state, dependency badges, credential submission with optimistic status updates. The goal rendering is already built.

## The State Shift

The current setup uses HTTP redirects. Click "Configure Numbrrs" → navigate to a new page → `returnTo=signal` → submit credentials → 302 redirect back to Signal. Each connector setup is a separate page load. Simple, but it destroys the parent context on every navigation.

The accordion pattern needs everything in one DOM. Signal collapses, Numbrrs expands — that's an in-page transition, not a navigation. Credential submission becomes a `fetch()` POST. The response includes updated status. If the dependency is now satisfied, the accordion auto-advances: Numbrrs collapses, Signal re-expands at its next unsatisfied step. No redirect, no page reload, no lost context.

The backend extends `connectorSetupStatus()` to include nested dependencies recursively. One fetch gets the full tree. The component walks it to render collapsed badges and expanded content.

## What Comes Next

Implementation: a new `<setup-dependency-wizard>` Lit component in the graphql module, composing `pages-goal-progress`. Extend the endpoint with recursive dependency resolution. Build, bundle, wire. The plan has three batches — backend graph, frontend accordion, wiring and integration.
