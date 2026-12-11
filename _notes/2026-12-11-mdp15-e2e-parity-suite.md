---
layout: post
title: "The E2E Suite That Proves Parity"
date: 2026-12-11
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [testing, playwright, e2e, migration]
---

# The E2E Suite That Proves Parity

The smoke test was doing one thing: proving 116 samples load without console errors. That's necessary but insufficient. A bar chart can render an empty canvas and pass smoke. A filter can re-render its dropdown without changing the chart it's supposed to drive. A table can display zero rows and report no errors. Smoke proves absence of crashes, not presence of behaviour.

This session built the layer above smoke — a permanent E2E harness that proves every DashBuilder capability actually works in casehub-pages. Not "loads" — works. Data flows through pipelines into charts. Filters change downstream components. Pagination moves between pages of real rows. Tabs switch content. Sidebar navigation loads different page configurations.

## What the suite looks like

The helpers came first. Five existing spec files had copy-pasted the same `openSample()`, `getComponentStatuses()`, and `countRenderedCharts()` functions — 363 lines of pure duplication across smoke, gallery, domain-samples, selector-filter, and theme-consistency specs. We extracted seven shared modules into `helpers/`: sample loading, component status introspection, assertions, filter interaction, navigation, table helpers, and a barrel export. Every new spec and every refactored old spec imports from the same place.

![E2E test suite architecture](images/e2e-parity-architecture.svg)

The parity specs are one file per sample category — 17 new files covering all 18 categories in the gallery. Each spec goes beyond smoke: charts assert that canvas elements contain data with numeric columns. Tables verify sorting produces sort indicators and pagination changes visible rows. Cross-filter tests prove that selecting "ICU" in Patient Tracker changes the markdown panel from "25 patients" to "5 patients" — not just that the dropdown accepted the click. Layout specs navigate between sidebar pages and tabs, verifying that the destination page loads its own data components.

The interesting case was real-time. The Polling sample uses `refreshTime` with JSONata expressions — entirely client-side, no server needed. The dataset re-evaluates its expression on a timer and accumulates rows. The test opens the sample, reads the row count, waits seven seconds, reads again, and asserts growth. The Server-category samples are different: they connect to `ws://localhost:8090/ws/push` and expect a Quarkus backend. For those, we built a lightweight Node mock that speaks just enough of the pages push protocol — accepts a `listen` message, sends back a column schema, then pushes periodic data rows. The Playwright config starts it alongside `http-server`, and the server parity specs intercept `WebSocket` construction to redirect port 8090 to 8082.

## The numbers

The suite went from 175 tests in 21 files to 685 tests in 39 files. Every sample category now has behavioural assertions, not just load-and-hope. The CI workflow runs on every PR in a separate GitHub Actions job — Chromium only, parallel with the existing build/lint/unit pipeline, with trace capture on retry and artifact upload on failure.

## What comes next

The reviewer flagged four of the seventeen parity specs as smoke-level — graph editing, grid editing, interactivity, and theming have load-and-no-errors assertions but don't yet test interactions like node selection, panel drag, or theme switching. Those are worth deepening in a follow-up pass, now that the shared helpers exist to make writing deeper assertions cheap. The filter helpers also only find the first `pages-selector` on a page — multi-selector dashboards would need scoped queries. And the `waitForTimeout(2000)` pattern inherited from the original specs could be replaced with deterministic waits in the shared helpers, which would reduce flakiness across the entire suite.
