---
layout: post
title: "One Node Type"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [architecture, manifest, dag, unification]
series: issue-481-unified-connector-dag
---

# One Node Type

The connector system had two manifest types that modelled the same thing. `ProviderManifest` described credential families — Google, Microsoft, Twilio — with their OAuth configuration, consent strategies, and flow declarations. `ConnectorManifest` described everything else: the connectors that actually send and receive messages, with their produces/requires/provides forming a dependency DAG.

The split existed because providers came first as a credential-sharing mechanism, and connectors came later with the capability DAG. But a provider is a connector. It's a node in the same graph — one that provides shared credential infrastructure rather than chat or email capability. The `auth.family: google` link on `calendar-google` was a DAG edge wearing a different uniform.

This change deletes `ProviderManifest` entirely. The DAG has one node type.

## What moved where

The provider-specific fields — `consent`, `consoleUrl`, `consoleLabel`, `instructions`, `flowDeclarations` — moved into `ConnectorManifest.AuthDeclaration`. They're auth concerns, and that's where auth lives. A compact constructor keeps existing code working without touching every construction site.

![Before and after: two types become one](images/481-before-after-dag.svg)

The inner types followed: `OAuthDeclaration`, `ConsentStrategy`, `FlowDeclaration`, `GrantType` all moved from `ProviderManifest` to `ConnectorManifest`. Every consumer — `DependencyResolver`, `OAuthConfigRegistry`, the graphql layer — now references `ConnectorManifest` types exclusively.

## The loader changes

`ConnectorManifestLoader` gained two things. First, directory scanning: it now reads `META-INF/connectors/*.yaml` in addition to the per-module `META-INF/connector-manifest.yaml`. This is where the migrated provider YAMLs live — same format, same parser, different discovery path.

Second, the enrichment became self-resolving. The old pattern took a separate `Map<String, ProviderManifest>` families parameter and merged provider data into connector auth blocks. The new pattern identifies family heads from the manifest list itself — any connector with `consent`, `flowDeclarations`, or `consoleUrl` on its auth but no `auth.family` is a family head. Members get enriched from the head's auth block.

![Family enrichment flow](images/481-enrichment-flow.svg)

The merge strategy is connector-specific data wins: if `calendar-google` declared its own fields, those survive enrichment. Provider data fills gaps only.

## The ID collision

Two providers shared their ID with their connector: `truelayer` (both provider and bank connector) and `twilio` (both provider and mobile connector). In the old model this was fine — different types. In the unified model, same type, same ID, collision.

The fix was straightforward: these are single-connector families. The distinction was always artificial. We absorbed the provider data directly into the connector's auth block and dropped `auth.family`. The connector IS the family head. The other three providers — google, microsoft, github — have distinct IDs from their member connectors and migrated normally to `META-INF/connectors/*.yaml`.

## DependencyResolver simplified

`DependencyResolver` dropped its `Map<String, ProviderManifest> families` constructor parameter. It used to look up a family provider separately to find flow declarations and grant types for OAuth resolution. Now all that data is on the enriched connector's own auth block — `auth.flowDeclarations()` has everything. Three constructors collapsed to two.

The change propagated through `OAuthConfigRegistryCreator` in the lifecycle module too — it was building a families map from `ProviderManifestLoader.discover()` to construct OAuth configs. Now it reads consent and flows from each connector's enriched auth directly. Simpler, and one fewer classpath scan at startup.

The next step is #485 — a DAG-scoped admin UI that presents the unified graph with nested group navigation. Now that the graph has one node type, the UI can stop maintaining separate provider and connector surfaces.
