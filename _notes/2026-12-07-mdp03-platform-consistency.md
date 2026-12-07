---
title: "Platform Consistency: Naming, Rendering, and the Vite Alias Trap"
entry_type: note
subtype: diary
author: mdp
date: 2026-12-07
projects: [casehubio/casehub-mosaic]
tags: [naming-convention, org-diagram, vite, gallery, yaml]
status: draft
---

# Platform Consistency: Naming, Rendering, and the Vite Alias Trap

Three unrelated issues, one throughline: the platform had grown inconsistent in ways that only surfaced when you tried to use things outside their original context.

## The Filename Convention Nobody Was Following

`detectDiagramTypeFromSrc()` has been in mosaic-core for months — a ten-line function that extracts the document type from `name.type.yaml` filenames, letting diagram components pick the right renderer without parsing YAML. The problem: almost none of the fixture files actually followed the convention.

`document-processing.yaml` is a case definition. `gastown-org.yaml` is an org structure. The org archetypes — `market.yaml`, `matrix.yaml`, `pipeline.yaml` — are all org structures. The SWF test fixtures had duplicates: `simple-workflow.yaml` alongside `simple-workflow.swf.yaml`, the first without the type segment, the second with it. Tests loaded the untyped version.

![Before and after the naming convention](images/naming-convention-before-after.svg)

We renamed 29 files across four packages. Case fixtures became `.case.yaml`, org archetypes became `.org.yaml`, agent-viewer patterns became `.pattern.yaml`, pipelines `.pipeline.yaml`, viewer descriptors `.viewer.yaml`. The SWF duplicates were consolidated — the untyped copies deleted, test references updated to point at the `.swf.yaml` versions.

One of those `.swf.yaml` files had a stray null entry in its `do:` list — a bare `- ` with no value. This had been invisible because tests loaded the untyped copy that didn't have it. When we consolidated, twelve tests broke with `Cannot convert undefined or null to object` from the OWS graph-builder. A one-line fix.

A CI lint script (`yarn yaml-naming-check`) now scans all fixture directories and fails if any domain YAML file lacks the type segment. The convention is enforced going forward.

## The Org Diagram That Collapsed to Zero

The org-diagram rendered perfectly in the gallery examples app but showed only text panels — escalation chains and supervision hierarchy — when embedded in the relationship editor's diagram tab. The toolbar said "3 units, 7 agents, 11 rels." The data was flowing. The graph canvas was invisible.

![Height collapse in flow layout](images/org-diagram-height-fix.svg)

The root cause: CSS height inheritance. The org-diagram's root container uses `height: 100%`, the graph canvas uses `height: 100%`, but those percentages need an ancestor with an explicit height. In the gallery, the page component provides `height: 100%` all the way down from `height: 100vh`. In the relationship editor's tabpanel, there was no height constraint — the diagram resolved to 0px and the canvas rendered nothing.

The text panels still appeared because they have intrinsic content height — they don't depend on percentage-based sizing.

Two fixes: a `min-height: 400px` default on the org-diagram's `:host`, and an explicit `height: 500px` on the relationship editor's diagram tabpanel. We also hid the stencil palette and properties panel when `readonly` is set — they consumed canvas space for no purpose in a read-only context.

## The Vite Alias Trap

This one was pre-existing but only discovered while adding the YAML↔diagram scroll sync demo to the gallery. Every `.casehub-packages` alias in `examples/vite.config.ts` pointed to `src/` — a directory that doesn't exist in the synced SNAPSHOT packages. Only `dist/` ships.

The existing gallery pages worked by accident: they imported mosaic components (which resolve to local source via auto-generated aliases) and never triggered the broken pages aliases directly. The new `casehub-diagram-with-source` component imports `@casehubio/pages-diagram-core`, which hit the broken alias and failed silently.

We fixed all fourteen aliases to point to `dist/`. The gallery bootstraps cleanly now — pages like `@casehubio/pages-ui-components/status-badge` that were previously causing 500 errors during dep-scanning resolve correctly.

The Playwright test for the new gallery page verifies the full component tree: ARIA attributes on the host (`role="region"`, `aria-label`), the split-pane structure (editor pane, divider with `aria-orientation="vertical"`, edit toggle with `aria-pressed`), and that the inner `casehub-diagram` renders via the slot.

The common pattern across all three: things that worked in their original context failed when used elsewhere. The naming convention worked when you parsed the YAML. The diagram rendered when its parent had height. The aliases resolved when nobody imported the broken paths. Each fix closed a gap between how the platform was designed to work and how it was actually wired.
