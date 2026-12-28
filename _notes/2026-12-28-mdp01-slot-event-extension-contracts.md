---
layout: post
title: "Two Event Systems, One Component"
date: 2026-12-28
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [web-components, extensibility, slots, custom-events, lit]
---

# Two Event Systems, One Component

Mosaic's contributor-facing components — `contributor-workbench`, `notification-inbox`, `channel-activity`, `narrative-timeline`, `similarity-panel` — were built to work inside CaseHub workbenches. They talked to their parent through the `pages-event` bus: a single `CustomEvent` name with a topic discriminator in the detail payload. Internal plumbing. Worked fine for orchestration within the pages ecosystem.

Then devtown needed to use these components with its own domain-specific panels. PR stats next to contributor scores. Review-specific notification content. GitHub intelligence alongside the standard conversation feed. The existing approach was wrapper components that rebuilt the mosaic component's layout from scratch. That defeats the point of shared components.

The question: how should mosaic components expose extension points?

## The first-principles decision

The obvious answer was to extend the existing `pages-event` pattern. Consistent, already understood, all the parent workbenches already listen for it.

But extension events serve a different audience. A downstream app shouldn't need to understand an internal routing protocol to listen for "a contributor was selected." The `pages-event` pattern erases type information — everything arrives as `CustomEvent<{ topic: string; payload: unknown }>`. No IDE autocomplete, no compile-time safety on the payload shape.

Direct named `CustomEvent`s solve this cleanly:

```typescript
this.dispatchEvent(new CustomEvent('contributor-selected', {
  detail: { actorId, globalScore },
  bubbles: true, composed: true,
}));

declare global {
  interface HTMLElementEventMap {
    'contributor-selected': CustomEvent<ContributorSelectedDetail>;
  }
}
```

Consumers get typed `addEventListener`, framework-native bindings (`@contributor-selected` in Lit), and zero coupling to pages internals. The `HTMLElementEventMap` augmentation means TypeScript catches typos and wrong payload shapes at compile time.

![Extension pattern — slots and typed events](images/363-extension-pattern.svg)

Both mechanisms coexist. The same user action — selecting a row in the similarity panel — fires the internal `pages-event` for the parent workbench and a direct `precedent-selected` for downstream consumers. Different audiences, different contracts.

## Slots with a constraint

Web component `<slot>` elements are the natural injection point for downstream content. The interesting constraint: column renderers in `pages-table` return `TemplateResult` fragments, not shadow-rooted content. A `<slot>` inside a cell renderer simply doesn't work — there's no shadow boundary for it to project through.

The workaround is straightforward. Slots live at the component level, not inside table cells. The component emits events with the selected row's data, and slotted content reacts to those events. The downstream app wires it up:

```html
<agency-similarity-panel>
  <div slot="detail-panel" id="my-detail"><!-- populated on precedent-selected --></div>
</agency-similarity-panel>
```

Five components, twelve slots, seven typed events. Each component exports its event constants and payload interfaces from an `events.ts` module, with `HTMLElementEventMap` augmentation for type safety at every call site.

The narrative timeline was the most interesting case — steps needed to become clickable, which meant adding `role="button"`, `tabindex="0"`, keyboard activation, and hover styles to content that was previously static. A small change that touches the accessibility contract, not just the data contract.
