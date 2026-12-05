---
layout: post
title: "The Gallery That Couldn't Grow"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [gallery, infrastructure, web-components, developer-experience]
---

# The Gallery That Couldn't Grow

The mosaic gallery had 59 component demos and needed 23 more. I looked at what adding one would take: create a page file, add a vite alias, add a NAV entry in the sidebar, add a switch case in `renderPage()`, add an import in `main.ts`. Five touch points, three files, and a 60-line switch statement that only grew.

That's not a gallery. That's a ledger.

## The 27-item sidebar

The sidebar had six categories. One of them — "Components" — held 27 items spanning eight different domains: work items, trust scores, SLA indicators, GDPR erasure actions, channel activity, case exploration, compliance summaries, and preferences editors. All in one flat list. Trust-related components were split across "Components" and "Composed". The grouping told you nothing about where to find what you wanted.

The issue said "add 23 missing components." We could have mechanically created 23 more page files and grown that catch-all to 50 items. Instead we fixed the structure first.

## What the cleanup looked like

Three extractions made the difference.

An `examplePageStyles` CSS module replaced ~800 lines of duplicated style blocks. Every gallery page had been copy-pasting the same `:host`, `h2`, `.demo-section`, `.event-log`, and `.controls` styles. Now they import one shared module and add only page-specific overrides.

An `EventLogMixin` replaced 16 inline reimplementations of the same pattern: a `@state()` array, a method that prepends a timestamped message and caps at 10 entries, a render block that shows a `<pre>` in a styled div. The mixin does one thing and every page that needs event logging uses it.

A `generateMosaicAliases()` function replaced 41 manual vite alias entries. It scans `components/` and `packages/`, reads each `package.json`, and returns aliases for everything with a `@casehubio/mosaic-*` name. Two components (`casehub-diagram` and `swf-diagram`) lack an `index.ts`, so they get explicit overrides placed before the auto-generated batch. Everything else resolves automatically — including the 23 we were about to add.

## Killing the switch statement

The gallery shell had a `renderPage()` method with 60 case statements mapping hash routes to custom element tags. Adding a component meant adding a case. The fix was making the NAV data the single source of truth.

```typescript
interface NavItem {
  id: string;
  label: string;
  hash: string;
  tag: string;  // the actual custom element tag
}
```

A `nav()` helper builds the hash from the category and ID. `renderPage()` collapsed to four lines:

```typescript
private renderPage() {
  const item = this._allItems.find(i => i.hash === this.currentPage);
  const tag = item?.tag ?? 'agency-example-workbench';
  return staticHtml`<${unsafeStatic(tag)}></${unsafeStatic(tag)}>`;
}
```

Lit's `unsafeStatic` is safe here because the tag comes from the developer-controlled `NAV` constant, not user input. The 60 switch cases are gone. Adding a component is now one line in the NAV array — one place, not three.

## 14 categories from 6

The restructured NAV breaks the catch-all into domain-aligned groups matching the project's own CLAUDE.md component taxonomy: Work Items, Agent Config, Trust & Compliance, SLA & GDPR, Case & Diagrams, Agency & Orchestration, Channel & Conversation, Audit & Events, Evolution, Infra & Ops, Notifications, Sessions, Documents, Layout. The largest category has 10 items. The old one had 27.

![Gallery NAV restructure — before and after](images/gallery-nav-before-after.svg)

## The 23 that were missing

With the infrastructure in place, adding the missing components was straightforward. Each gets a page file that imports `examplePageStyles` and `EventLogMixin`, creates inline mock data matching the component's types, and shows multiple scenarios — different states, different configurations, edge cases.

The interesting ones: `evolution-config` has five sub-components (`deny-pattern-editor`, `evolution-inbox`, `watch-pattern-editor`, `gate-policy-editor`, `evolution-streams`), each getting its own scenario section. `evolution-workbench` reuses the sample data the component already ships with. The infra components — `cluster-panel`, `topology-viewer`, `reconciliation-status` — each show nodes in multiple states (healthy, degraded, offline; converged, drifted, faulted) so the gallery demonstrates visual differentiation, not just rendering.

The gallery went from 59 pages to 82, covering every component in the monorepo.

## The pattern that matters

The real win isn't the page count. It's the cost of the next component. Before: five touch points across three files, a vite alias to remember, a switch case that keeps growing. After: one `nav()` call and one page file. The infrastructure absorbs the complexity so the page can focus on showing the component.the ta
