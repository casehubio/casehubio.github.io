---
layout: post
title: "The Catalog That Learned Its Name"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [plugin-manifest, step-catalog, namespace, search, graphql]
series: issue-843-unify-step-catalog-manifest
---

# The Catalog That Learned Its Name

The step catalog in Pages had a flat model problem. Every action was described by six fields — name, description, invokeKind, source, inputCount, outputCount — and that was it. No way to express what namespace a step belongs to, no tags for discoverability, no version tracking, no lifecycle status. When we built the PluginManifest model in #309 for platform, it had all of these. The catalog browser in Pages couldn't see any of them.

The goal was straightforward: make `PluginManifest` the primary data type flowing through every catalog path, then render what it carries.

## Three Paths, One Type

The catalog browser has three data paths — client-side TS plugins via `RegistryCatalogSource`, the Java backend via `GraphqlCatalogSource`, and a REST fallback. All three needed to produce manifest data. The design decision was to keep the flat fields alongside the manifest for backward compat, but make the manifest the authority for everything new.

![Three data paths converging on PluginManifest](images/2026-12-31-manifest-data-flow.svg)

The core of it is a pure function: `toManifest(def: Definition): PluginManifest`. It lives in yaml-core/manifest, takes a step definition, and produces the full manifest shape — identity (name, version sentinel "0" for step primitives), capabilities (always `step.primitive` namespace), discoverability (description, JSON Schema for inputs/outputs, tags built from capability/domain fields), and default content/lifecycle values.

```typescript
const tags: string[] = [];
if (def.capability) tags.push(`capability:${def.capability}`);
if (def.domain) tags.push(`domain:${def.domain}`);
```

The tag construction is the bridge between the old world (flat `capability` and `domain` strings on a Definition) and the new world (a structured tags array on the manifest). A step with `capability: 'http'` and `domain: 'networking'` gets tags `['capability:http', 'domain:networking']`. A step with neither gets an empty array. No migration needed — the mapping is computed on the fly.

## What the UI Gained

![Before and after: flat fields vs manifest-enriched model](images/2026-12-31-catalog-before-after.svg)

The catalog browser now shows namespace badges on every action item — `step.primitive` in blue, `resource.type` in green. These are extracted from the first capability in `manifest.capabilities.provides`, so they're data-driven. When versioned plugins or new namespaces arrive, the badges appear without code changes.

Namespace filter chips sit alongside the existing source and portability filters. Click `step.primitive` to see only step primitives; click `resource.type` to see only resources. Multiple selection, combinable with text search.

The search itself expanded. It still matches name and description, but now also matches against capability namespace:name strings (`step.primitive:rest-call`), tags, and intent patterns. A user searching "http" finds the rest-call action because it has `capability:http` in its manifest tags — before this change, they'd have needed to know the action's name.

The detail view gained a version badge, lifecycle status indicator (ACTIVE/DEPRECATED/SUPERSEDED with color-coded styling), and a tags list.

## Java Parity

The Java backend needed its own manifest construction — SmallRye GraphQL generates the schema from Java records, so we created eight manifest DTO records mirroring the TS types. `StepCatalogService` now reads `capability` and `domain` from YAML definition files and constructs `PluginManifestDto` with the same mapping rules as the TS `toManifest()`. The GraphQL schema gained the manifest field automatically.

The backward compat story is clean: when a newer frontend talks to an older backend that doesn't return manifest, the data sources construct one from the flat fields using `manifestFromFlat()`. The old queries still work. New queries get the full manifest.

## A Gap Claude Caught

During the wrap review, Claude flagged a path I'd missed: the direct `_loadDetail` GraphQL query that fires when no `CatalogDataSource` is mapped. It was still requesting only flat fields — no manifest in the query, no fallback construction. The detail view's manifest sections would have silently not rendered on that path. A one-line query update and a `manifestFromFlat` call fixed it, but it's the kind of wiring gap that only shows up when you trace every path end-to-end.

## What This Opens Up

The manifest is now the primary data type across the entire catalog stack — TS client, Java backend, GraphQL wire format, and UI rendering. When versioned plugins land, the version badge shows real versions instead of "0". When lifecycle management arrives, the DEPRECATED indicator warns users before they wire a deprecated step into a playbook. And because the namespace chips are data-driven, new namespaces from future plugin types appear automatically.

The flat fields are still there, still work, and cost nothing. They'll fade out of significance as more consumers read the manifest directly.
