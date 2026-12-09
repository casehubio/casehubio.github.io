---
layout: post
title: "TCK Parity: PlaybookLevelRegistry Lands in TypeScript"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [tck, yaml-core, playbook-levels, conformance]
---

# TCK Parity: PlaybookLevelRegistry Lands in TypeScript

The playbook language has five conformance levels — foundational through expert — each one a superset of the capabilities below it. The Java platform has had `PlaybookLevel`, `PlaybookLevelRegistry`, and `LevelFilteredRegistry` for a while now, enforcing which actions a given conformance level can resolve. The TypeScript port in pages had none of this. That's gap N13 in the TCK parity list, and it's the kind of gap that lets subtle capability mismatches slip through uncaught.

The port itself was straightforward, but the type mapping wasn't a straight copy. Java's `PluginRegistry` is both a mutation surface (register, unregister) and a query surface (resolve, availableActions). The TS codebase split those concerns: `PluginRegistry` handles registration and produces a `CatalogSource`, while `Catalog` is the read-only query interface. So `LevelFilteredRegistry` in Java wraps a `PluginRegistry`; the TS equivalent — `LevelFilteredCatalog` — wraps a `Catalog`. Same filtering logic, different integration point.

![Playbook level hierarchy showing cumulative capabilities per level](images/playbook-level-hierarchy.svg)

The cumulative model is the interesting design choice here. Each level doesn't define its own independent set of capabilities — it inherits everything from the levels below and adds its own. `MapPlaybookLevelRegistry` builds this with a running `Set` that grows as it registers each level. When `LevelFilteredCatalog` wraps a catalog at level "foundational", it only resolves actions whose `capability` field matches one of the three foundational capabilities. An action tagged `concurrency` simply doesn't exist at that level. This is how the TCK enforces that an executor claiming L1 conformance can't accidentally rely on L3 features.

Claude's code review caught one gap I'd missed: `resolveInferred` wasn't being delegated through the filtered wrapper. The `Catalog` interface has an optional `resolveInferred` method that some implementations use for fuzzy matching. Without delegation, wrapping a catalog that supports inferred resolution would silently drop that capability. Small fix, but exactly the kind of thing that surfaces three months later as a confusing "it used to work" bug.

Three files, 17 tests, all ported from the Java equivalents. `PlaybookCapabilities` carries the same 21 string constants (shared, client-only, server-only, risk-bearing). The domain query methods (`availableDomains`, `actionsInDomain`) live on `LevelFilteredCatalog` directly rather than on the `Catalog` interface — the Java versions are default methods on `PluginRegistry`, but adding them to `Catalog` is a broader interface change that should be its own decision, not a side effect of a port.
