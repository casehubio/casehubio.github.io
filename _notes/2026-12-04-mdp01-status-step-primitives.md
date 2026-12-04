---
layout: post
title: "Composable Status Lists — Extracting a Shared Primitive"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [primitives, web-components, lit, architecture, refactoring]
---

# Composable Status Lists — Extracting a Shared Primitive

I kept noticing the same visual pattern across the codebase: a vertical or horizontal list of items, each with a coloured status dot and a label, connected by lines. `PagesGoalProgress` renders it for setup flows. `PagesEventTimeline` renders it for execution histories. Three mosaic timelines (narrative, document, summarisation) each implement it again independently.

The pattern was clear enough. What took more thought was figuring out how to extract it without creating a primitive that encoded the wrong things.

## The status vocabulary trap

The first instinct was to define a union type — `completed | active | pending | failed | skipped | blocked` — that covered all consumers. But that's domain knowledge baked into what should be a visual primitive. `PagesGoalProgress` uses `satisfied` (not `completed`). EventTimeline uses `failed` and `skipped` (which goal-progress doesn't have). Every future consumer would need to petition the primitive for new status values.

The fix was to separate the visual from the semantic. The primitive uses variant names — `success`, `accent`, `neutral`, `danger`, `info`, `warning` — the same vocabulary as the existing `PagesStatusDot` component and the `--pages-{variant}-9` design tokens. Consumers map their domain status to a variant at the boundary:

```typescript
function goalStatusToVariant(status: GoalStatus): StatusStepVariant {
  switch (status) {
    case 'satisfied': return 'success';
    case 'active': return 'accent';
    case 'pending': return 'neutral';
    case 'blocked': return 'danger';
  }
}
```

One mapping function per consumer. The primitive never needs to change when a new consumer has a new status concept.

## Three layers, each independently useful

![Status step primitive layers and consumer composition](images/status-step-layers.svg)

The architecture stacks three layers:

**Types** — `StatusStepNode` is deliberately minimal: `{ id, label, variant }`. No `description`, no `timestamp`, no `detail`. Those are domain concerns — consumers carry them in closures through the render callback.

**Item render function** — `renderStatusStepItem(node, content?)` produces the dot + label + optional content. This is a convenience, not a requirement. Consumers can use it or ignore it and render items however they want.

**List web component** — `<pages-status-step-list>` is where the real value lives. It handles direction-aware layout (vertical or horizontal), connector rendering between items, keyboard navigation via `RovingTabindexMixin`, and selection events. The `direction` property drives everything — flex direction, connector orientation, keyboard axis — so vertical and horizontal lists are both just instances of the same component.

The key insight that shaped this was treating vertical and horizontal as first-class composable primitives rather than modes. Each list instance owns its own direction and keyboard axis. If you nest a horizontal list inside a vertical list's item content, they don't conflict — up/down and left/right are independent. The nesting is emergent, not engineered.

## The shadow DOM styling boundary

Claude's review caught the critical issue I'd missed. The `renderItem` callback's output lives inside `PagesStatusStepList`'s shadow root, but the CSS classes used in that output are defined in the consumer's shadow root. Shadow DOM scoping means the styles never reach the rendered elements — functionally correct but visually broken.

The fix is an `additionalStyles` property. Consumers extract their callback-specific styles into a `CSSResult[]` and pass it to the list, which adopts them into its own shadow root alongside its base styles:

```typescript
<pages-status-step-list
  .items=${stepNodes}
  .renderItem=${this._renderGoalItem}
  .additionalStyles=${[goalItemStyles]}
></pages-status-step-list>
```

This is the kind of thing tests don't catch — they query DOM structure and text content, not computed styles. Worth a visual regression test eventually.

## Event forwarding — keeping domain contracts

Both consumers intercept the primitive's `status-step:select` event, stop its propagation, and re-emit their own domain event. `PagesGoalProgress` emits `goal:selected`. `PagesEventTimeline` emits `event-timeline:node-selected` with the original `EventTimelineNode` and index.

Without this forwarding, the primitive's event would bubble through the consumer's shadow DOM with `composed: true` and reach external listeners with the wrong topic — a silent breaking change. The pattern is straightforward, but it's the kind of thing that's easy to skip because the component "works" without it.

## What stays domain-specific

EventTimeline's compact layout (`renderCompactTimeline`) is out of scope. It's a summary visualisation with `role="img"`, single-click-to-expand, and temporal weight spacing. Different interaction model, different ARIA semantics. Forcing it into the status-step list primitive would have required adding complexity that benefits exactly one consumer.

The result is that `PagesEventTimeline` has two composition patterns: `PagesStatusStepList` for vertical and horizontal layouts, its own compact renderer for the summary strip. This is explicit, not a compromise.

## The net effect

The extraction deleted more code than it added. `GoalBreadcrumbItem` as a separate web component is gone. The vertical and horizontal timeline renderers are gone. What remains is a shared primitive that handles the mechanical complexity — keyboard navigation, direction-aware connectors, ARIA attributes — while consumers focus on what makes their domain unique.

The primitive is TS-only, sitting in `@casehubio/pages-primitives/status-step`. No YAML surface — that's the domain components' job. The mosaic timelines (narrative, document) can adopt it when they migrate into this repo, but they weren't design drivers. Two real in-repo consumers shaped the abstraction; hypothetical future ones did not.
