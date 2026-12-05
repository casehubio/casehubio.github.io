---
layout: post
title: "The Gallery That Couldn't Show Its Own Components"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [gallery, showcase, parser, runtime, bug-fix]
---

# The Gallery That Couldn't Show Its Own Components

The examples gallery had been accumulating health issues. Four packages with working Lit components and their own gallery.html files had never been wired into the aggregate showcase — `pages-step-viewer`, `pages-goal-progress`, `pages-three-way-viewer`, and `pages-filter-bar`. Meanwhile, `gallery.sh` only checked whether `pages-runtime/dist/` existed, never whether it was stale. And three orphaned `.map` files in dist were producing source-map warnings every build.

That was the ticket. What I found was more interesting.

## The Stale Dist Problem

When a TypeScript source file is renamed or moved, `tsc` emits the new output but leaves the old artifact behind in `dist/`. Three files — `panel-registry` in pages-runtime, `horizontal` and `vertical` renderers in pages-viz — had been renamed months ago. Their stale `.map` files pointed at sources that no longer existed, triggering `Failed to parse source map` warnings on every webpack build.

The fix to `gallery.sh` compares the newest `src/*.ts` mtime against `dist/` and runs `yarn clean && yarn build:packages` when stale. This catches both the initial build case and the drift case.

## Four Missing Showcase Samples

Each new sample follows the existing pattern: a `.page.yaml` defining the page grid with the component and an inline description, plus a companion `.ts` script that configures the component with representative data.

The companion scripts have a constraint I hadn't expected — the gallery eval's them through a `stripTs()` regex that only strips type annotations starting with an uppercase letter. So `(e as CustomEvent).detail` gets stripped correctly, but `function logEvent(source: string, e: Event)` leaves `: string` behind and throws a syntax error. I rewrote the scripts in plain JS where it mattered.

## Three Bugs That Were Already There

Testing the new samples in the browser uncovered three pre-existing runtime bugs.

**`extractUrlParams` crashed on non-array properties.** `loadSite` in `site.ts` passed `root.props["properties"]` directly to `extractUrlParams` as a `ParamDef[]`. When the first page has grid panels with a `properties` map — `{width: "100%", navGroupId: "ChartsNav"}` — that value is a plain object, not an array. The `for..of` loop threw `paramDefs is not iterable`, preventing the entire page from rendering. Every sample with a `properties` block on its first grid panel was broken. The fix is an `Array.isArray` guard.

**The grid parser silently dropped shorthand component keys.** The page parser only called `desugarComponent` for grid items with an explicit `type` key. Items using shorthand keys — `div`, `html`, `markdown`, `split`, `dock-bar`, any of the dozen-plus forms the desugar function handles — were silently dropped. No component was created. The fix checks whether the entry has any key besides `at`/`placement` — if it does, it has content to desugar.

**Tab navigation samples were missing their slot targets.** Five samples use the `targetDivId` pattern — a `tabs` component that renders navigation, with content going into a matching `div` element. Four of them had an empty grid cell where the div should be — just `- at: { x: 0, y: 1, w: 12, h: 1 }` with no `div:` key. Combined with the grid parser bug above, these cells produced nothing. The Charts sample, Metrics and Gauges, Selectors and Filters, and Kepler Metrics all rendered blank content areas.

![Gallery health changes across four layers](images/gallery-health-layers.svg)

## The Bug Discovery Chain

The interesting thing about these three bugs is that they were connected. The `extractUrlParams` crash was the loudest — it threw a visible error and prevented page rendering entirely. Fixing that made the Charts sample load without errors, but the content area was still empty. That led to the grid parser investigation — the empty grid cell had no component because the parser didn't recognise `div:` as a component key. Fixing the parser exposed the fact that the YAML didn't have `div:` at all — it was just a bare `at:` entry that someone assumed would auto-wire as a slot target.

Each fix peeled back a layer to reveal the next problem underneath.

I also filed #767 for a separate issue discovered during testing — pills and tabs without `targetDivId` don't expand their slot content panels vertically. The Navigation Rebinding sample is affected. That one needs a runtime layout fix, not a YAML change.
