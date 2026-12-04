---
layout: post
title: "Selection Modes — Teaching a Primitive Three Ways to Interact"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [primitives, web-components, lit, reactive-controllers, a11y]
series: issue-765-statussteplist-selection-mode
---

# Selection Modes — Teaching a Primitive Three Ways to Interact

The [status step list primitive](/docs/blog/2026-12-04-mdp01-status-step-primitives.md) landed with one interaction model baked in: click an item, it fires `status-step:select`, the consumer decides what that means. That worked for the three consumers that existed at the time — goal progress, event timeline, step wizard — because they all happen to want single selection.

Mosaic needs to migrate three timeline components onto the same primitive, and two of them don't fit. NarrativeTimeline is read-only display — no selection at all. DocumentTimeline needs range selection — pick snapshot A and snapshot B for a diff comparison. Forcing either into the single-select model would mean the primitive is shaping the consumer instead of the other way around.

## The controller extraction

The existing selection logic — Enter/Space key handling, click dispatch, the `_selectItem` method — was inline in the component class. Extracting it into a Lit reactive controller was the natural move: controllers encapsulate a behaviour pattern and its lifecycle (listener setup on connect, teardown on disconnect) without subclassing.

`SingleSelectController` is a straight extraction. It owns the keydown listener for Enter/Space, dispatches clicks by index, checks for disabled items, and emits the same `status-step:select` event the component always emitted. The component's `_handleActivation` and `_selectItem` methods disappear; the controller does the same work from the outside.

The interesting part is lifecycle management when switching modes at runtime. Lit's `removeController` doesn't trigger `hostDisconnected` — it just removes the controller from the update cycle. The keydown listener that was attached in `hostConnected` survives. Each controller needed an explicit `teardown()` method that removes its listeners, called by the host before `removeController`. Without that, switching from `single` to `none` mode left a ghost listener that still fired selection events.

## Three modes, one property

```typescript
@property({ attribute: 'selection-mode' }) selectionMode: SelectionMode = 'single';
```

The `willUpdate` lifecycle handles mode transitions: tear down whatever controller exists, then stand up the right one for the new mode.

**Single** is the default. `SingleSelectController` attaches, roving tabindex is active, everything works exactly as before. Existing consumers — `PagesGoalProgress`, `PagesStepWizard`, `PagesEventTimeline` — don't set `selectionMode`, so they get `'single'` and nothing changes.

**None** is the simplest. No controller attaches. The roving tabindex mixin is neutered by switching `rovingSelector` to match nothing (`[data-roving-none]`). Items render without `tabindex`, without click handlers, without hover states. The `ssl-list--static` CSS class suppresses the pointer cursor. It's a pure display list — the visual structure without any interaction cost.

**Range** is the one that required actual design. `RangeSelectController` manages an anchor/extent pair. First click (or Enter) sets the anchor. Second click sets the extent. Shift+click moves the extent without resetting the anchor. The controller normalises the range so `startIndex` is always less than or equal to `endIndex`, regardless of selection order — consumers don't need to care whether the user clicked top-to-bottom or bottom-to-top.

![Controller architecture showing mode switch and ARIA contracts](images/selection-mode-controllers.svg)

## The ARIA contract per mode

Each mode has a distinct ARIA surface:

| Mode | List attribute | Item attributes | Events |
|------|---------------|-----------------|--------|
| single | — | `aria-current` on selected | `status-step:select` |
| none | — | No `tabindex` | None |
| range | `aria-multiselectable` | `aria-selected` on items in range | `status-step:range-changed` |

Range mode also sets `data-in-range` on connectors between range items and `data-range-anchor`/`data-range-extent` on the endpoint items. These are styling hooks — the CSS adds a subtle glow on in-range connectors and an outline on the endpoints. Consumers with custom `renderConnector` callbacks won't get `data-in-range` on their custom markup, which is correct — they own their own visual treatment.

## What this opens up

The mosaic migration (#350) can now proceed. NarrativeTimeline sets `selection-mode="none"` and gets a display-only list. DocumentTimeline sets `selection-mode="range"` and listens for `status-step:range-changed` to drive its diff viewer. Neither needs to fight the primitive's assumptions about interaction.

The controller pattern also makes future modes cheap. If someone needs multi-select (discrete items, not a range), it's another controller implementing the same interface — `handleClick`, `teardown`, whatever query methods the render template needs. The host's `willUpdate` switch grows by one branch.
