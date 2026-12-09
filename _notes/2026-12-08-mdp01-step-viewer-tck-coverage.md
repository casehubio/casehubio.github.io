---
layout: post
title: "Closing the step-viewer visual coverage gap"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [step-viewer, tck, gallery, decorators, icons]
---

# Closing the step-viewer visual coverage gap

The step-viewer had a classic drift problem. The rendering infrastructure was complete — `DECORATOR_CONFIG` had all 36 entries, `step-dispatch.ts` routed every step kind, the CSS colour classes covered every icon group. But the gallery only exercised a fraction of it, and the tests only covered the happy path. The config existed; the proof it worked didn't.

Three issues mapped the gap: decorator badge rendering, action icon coverage, and gallery sections for `ControlStep` and `FusedPipelineStep`. All three turned out to be the same underlying problem — untested visual surface area.

## The decorator badge gap

The `DECORATOR_CONFIG` has 36 entries organised into colour groups: mauve for conditionals, teal for iteration, yellow for timing, red for synchronisation, blue for data flow, peach for control, green for mode, grey for metadata. Gallery section 15 (the isolated badge grid) was only rendering 9 of them. Section 3 (badges on step cards) showed 7. The remaining 22 decorators had config entries but zero visual exercise.

We also found a typo: the badge grid was passing `forEach` as lowercase `foreach`, which meant the lookup failed and the badge fell through to the default fallback icon. The kind of bug that only surfaces when you actually look at the gallery instead of trusting the config.

The fix was mechanical — add every missing decorator to both gallery sections and write label function tests for all 36 entries. The rendering coverage test verifies that `renderDecorators` with all 36 keys produces exactly 36 badges by inspecting the Lit TemplateResult internals.

## The action icon gap

The `ICON_MAP` had 16 entries. The ARIA catalog in `definitions.ts` registers 21 actions. The 7 `editor-*` actions, plus `expand`, `collapse`, `wait` (as an action, not a decorator), `show-markdown`, `spotlight`, `scroll-to-row`, and `simulated` — all rendering with the default grey `▸` icon instead of their own.

There was also a naming mismatch: the catalog registers `rest` but the icon map had `rest-request`. We added both as aliases.

A new `editor` CSS colour class (pink, matching graphql) groups the editor actions visually. The `expand`/`collapse` pair uses `▾`/`▴` — Claude caught that the original `collapse` symbol `▸` collided with the default fallback icon, which would have made collapsed tree items indistinguishable from unknown actions.

![Step-viewer coverage matrix — before and after](images/step-viewer-coverage-matrix.svg)

## ControlStep and FusedPipelineStep

These were the two step kinds with rendering components (`control-step.ts`, `fused-pipeline-step.ts`) already wired into `step-dispatch.ts` but no gallery presence. Gallery section 16 now shows pause/resume control steps resolved from YAML through the Walker. Section 17 constructs a fused-pipeline step manually — the fusion pass requires streaming metadata that the demo catalog doesn't provide, so the step object is built directly in JS with three stages.

## What this opens up

The gallery is now a complete visual reference for the step-viewer's rendering surface. When the next TCK level adds a new decorator or step kind, the missing gallery section and test will be the first signal — not a user report about a default icon showing up where it shouldn't.
