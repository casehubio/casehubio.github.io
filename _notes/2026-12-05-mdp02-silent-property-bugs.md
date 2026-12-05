---
layout: post
title: "Two Silent Bugs: When Properties Aren't Where You Think"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [parser, primitives, bug-fix, timing]
---

# Two Silent Bugs: When Properties Aren't Where You Think

Both bugs today were the same species: a value arriving at the right place, at the wrong time — or under the wrong name. Neither threw an error. Neither broke a test. They just quietly dropped data on the floor.

## The timing bug: rangeStartId before selectionMode

`PagesStatusStepList` has reactive properties for programmatic range selection — `rangeStartId`, `rangeEndId`, and `selectionMode`. The `willUpdate` lifecycle handles all three. The problem: if you set `rangeStartId` before switching `selectionMode` to `'range'`, the range controller doesn't exist yet. The value is processed, found to have no controller to sync to, and silently discarded. When `selectionMode` later changes and the controller is created, `rangeStartId` isn't in the `changed` map anymore — Lit already processed it.

The fix is five lines after the controller constructor:

```typescript
if (this.rangeStartId != null) {
  const startIdx = this.items.findIndex(n => n.id === this.rangeStartId);
  const endIdx = this.rangeEndId != null
    ? this.items.findIndex(n => n.id === this.rangeEndId) : null;
  this._rangeCtrl.setRange(startIdx >= 0 ? startIdx : null,
    endIdx !== null && endIdx >= 0 ? endIdx : null);
}
```

After creating `_rangeCtrl`, check whether the properties already have values. If they do, sync immediately.

This is a classic reactive framework pattern — property order isn't guaranteed, so any handler that depends on another property's side effect needs to handle the case where it ran first. Lit's `willUpdate` runs all property changes in a single batch, but the `changed` map only tracks what changed *this cycle*, not what's been set previously.

## The naming bug: `items` instead of `grid`

This one was hiding in `patchSlotReferences`, a function in the page parser that exists specifically to fix recursive navigation resolution. When a pills component stores "Tree View" as a slot child, and Tree View itself contains a tree with its own `navGroupId`, the tree's navigation needs to be resolved too. `patchSlotReferences` walks through grid items and slots, replacing unresolved page references with their resolved versions.

The function read from `component.grid`, patched the items, then wrote the result to `items`:

```typescript
return { ...component, items: patchedGrid, slots: patchedSlots };
```

The `Component` interface has `grid`, not `items`. The spread of `...component` preserved the original `grid` property. The patched version went to a property nobody reads. The entire recursive resolution — the reason the function exists — was silently doing nothing.

One character fix: `items` → `grid`.

![patchSlotReferences property mismatch](images/nav-slot-resolution-bug.svg)

The function had been there since navigation resolution was added. It compiled. It passed the existing tests (which only tested single-level nav resolution, where `patchSlotReferences` isn't needed). The gallery's Navigation Rebinding sample — pills containing pages that contain their own nav components — was the only place that exercised the recursive path, and it rendered as "pill bar visible, content empty." Not broken enough to investigate immediately; broken enough to notice once you clicked through.

## The pattern

Both bugs share a trait worth watching for: they're at the boundary between two concerns. The timing bug sits between Lit's reactivity and the component's controller lifecycle. The naming bug sits between the type system (which uses `grid`) and a function that was written thinking about the concept (items in a grid) rather than the property name.

Neither bug crashed. Neither was caught by the type checker — `items` isn't on the `Component` interface, but spreading an extra property onto an object literal is perfectly valid TypeScript. The only way to find them was to exercise the exact ordering that triggers the gap. In both cases, that ordering was the natural one a consumer would use.
