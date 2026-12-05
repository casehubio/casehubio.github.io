---
layout: post
title: "When Pair Selection Is Range Selection"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [primitives, web-components, architecture, statussteplist]
---

# When Pair Selection Is Range Selection

Three mosaic components had their own dot-and-connector timeline rendering. Each maintained its own CSS for the vertical line, its own dot styling, its own connector logic. When `PagesStatusStepList` landed in pages as a shared primitive, the migration looked straightforward — until `document-timeline` didn't fit.

The primitive supports single selection. `narrative-timeline` is read-only (no selection at all). `agency-timeline` delegates to `PagesEventTimeline`, which was already refactored to compose the primitive. Both map cleanly to `StatusStepList`. But `document-timeline` uses A/B pair selection — click one snapshot, shift-click another, and the connectors between them highlight for a diff comparison. That's fundamentally different from single-select.

I almost excluded it. The interaction model is too specialised, same rationale as `summarisation-timeline` with its multi-lane SVG. Then I stopped and thought about what the selection actually represents.

Document snapshots are ordered by round number. When you select round 2 and round 5, you're selecting a contiguous range — every connector between them lights up. This isn't arbitrary pair selection. It's range selection over an ordered sequence. The same pattern as selecting a date range on a calendar, or a row range in a spreadsheet. Well-understood, reusable, not domain-specific at all.

![Before/after: three independent implementations become one shared primitive with three selection modes](images/350-selection-modes-before-after.svg)

That reframing changed the design. Instead of excluding `document-timeline`, we extended `StatusStepList` with a `selectionMode` property — `single` (the default), `range`, and `none`. Internally, each mode is handled by a Lit reactive controller: `SingleSelectController` extracts the existing logic, `RangeSelectController` adds anchor/extent semantics with shift-click support, and `none` simply skips controller instantiation.

The `renderItem` callback handles the other axis of variation. Each component maps its domain types to `StatusStepNode` via a small adapter function, then renders its domain-specific content through the callback. `narrative-timeline` renders signal icons, confidence bars, and key-fact pills. `document-timeline` renders snapshot labels with trail-highlight badges. The primitive handles dots, connectors, keyboard navigation, and ARIA — the consumer handles meaning.

```typescript
private _renderNarrativeItem = (node: StatusStepNode, index: number): TemplateResult => {
  const step = this._steps[index];
  if (!step) return html``;

  return html`
    <span class="ssi-dot ssi-dot--${node.variant}" aria-hidden="true"></span>
    <span class="ssi-content">
      <div style="font-weight: 600; font-size: 14px; ...">${step.stepName}</div>
      ${step.signals.map(s => this._renderSignal(s))}
    </span>
  `;
};
```

The callback renders inside the primitive's shadow DOM, so inline styles are mandatory — CSS classes from the consuming component don't cross the shadow boundary. This is documented in the component-customisation-pattern protocol, and it's the right tradeoff: the primitive owns the layout and interaction; the consumer owns the domain rendering without needing to know how the primitive is structured.

One gap surfaced during code review: `StatusStepList` has no programmatic range API. The `RangeSelectController` manages anchor/extent state internally via clicks, but there's no way to set a range from code. `document-timeline` needs this for auto-selecting the last two snapshots when new entries arrive — the event fires correctly, but the visual highlight doesn't reflect. That's now tracked as pages #766. User-initiated clicks work; programmatic selection is the remaining piece.

The migration deleted roughly 180 lines of custom timeline CSS and DOM across the two components, replacing it with composition of a primitive that already handles dots, connectors, keyboard navigation, roving tabindex, and ARIA roles. The domain rendering — signal icons, confidence bars, trail badges — moved into `renderItem` callbacks. Each component shrank by about 40%.

The interesting part wasn't the implementation. It was recognising that "pair selection" and "range selection over an ordered sequence" are the same thing — and that recognising it turned an exclusion into an inclusion.
