---
layout: post
title: "Step Wizard — Horizontal Progression from the Same Primitive"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [lit, web-components, composition, primitives, step-wizard, goal-progress]
---

# Step Wizard — Horizontal Progression from the Same Primitive

The setup flows in connectors need multi-step goals — "Register with Signal" is actually three steps: enter number, verify SMS, confirm. The goal-progress sidebar (#757) shows which goal you're on. The step-wizard shows where you are within one.

I wanted them to compose via slots without either knowing the other exists.

## The Primitive Pattern Pays Off

`pages-status-step-list` was extracted as a composable primitive during the goal-progress work. It handles dots, connectors, roving tabindex, keyboard navigation, and selection events. The interesting question was whether the same primitive could drive a horizontal wizard layout where step items stack vertically (dot on top, label centred below) rather than the default row arrangement (dot left, label right).

It can — and the mechanism is the `additionalStyles` and `renderItem` extension points that were added for exactly this purpose. Goal-progress injects `goalItemStyles` for descriptions and muted labels. Event-timeline injects `_timelineItemStyles`. Step-wizard injects its own `wizardItemStyles` that overrides `.ssl-item` to `flex-direction: column` with centred alignment and equal flex distribution.

![Three consumers composing the same primitive](images/step-wizard-composition.svg)

Three consumers, one primitive, three different visual presentations — all sharing the same accessibility machinery.

## The Wizard Itself

The data contract is minimal:

```typescript
interface WizardStep {
  id: string;
  label: string;
  status: 'done' | 'current' | 'upcoming';
}
```

Done steps are green and clickable (for review). Current is highlighted with `aria-current="step"`. Upcoming steps are greyed out and disabled. Single-step goals get graceful degradation — no step bar rendered, just the content slot.

The composition pattern works in both directions. Goal-progress (vertical sidebar) can contain step-wizard (horizontal bar) in its content slot. Or step-wizard (horizontal bar) can contain goal-progress (vertical sidebar) in its step-content slot. Neither imports the other. Both showcase variations are in the aggregate examples gallery under Custom Components.

## Markdown Spacing

While verifying the showcase, I noticed heading and paragraph text running together — titles cramped against body text. The `* { margin: 0 }` reset in the showcase CSS strips browser-default heading margins, and the markdown renderer's `MARKDOWN_STYLES` only restored list spacing. Added heading `margin-top`/`margin-bottom` and paragraph margins to `content.ts`. Pre-existing issue, not caused by this branch.

## What This Opens Up

The connector setup wizard (casehubio/connectors#399) is the first consumer — a multi-step registration flow where each step has its own form. The step-wizard provides the horizontal progression bar; goal-progress provides the vertical goal chain. The two compose without coupling, which means either can evolve independently.
