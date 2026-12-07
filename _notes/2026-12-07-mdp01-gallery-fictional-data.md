---
layout: post
title: "The Gallery's Fictional Data Problem"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [agent-viewer, gallery, yaml, fixtures, type-ownership]
---

# The Gallery's Fictional Data Problem

The agent-viewer gallery had a credibility gap. Every component rendered correctly — disposition bars, coordination swim lanes, pattern views, the full taxonomy — but the data driving it was fiction. Leonardo da Vinci as a KYC identity extractor. Made-up compliance pipelines. The TypeScript types were right; the content was a lie that happened to parse.

The fix sounds simple: replace inline YAML with real definitions. But "real" turns out to be a question with layers.

## What the platform actually has

I expected a clean path: find the YAML, copy it in, done. Instead we found three different repos producing three different shapes of data, none of them matching the gallery's types exactly.

Eidos has agent descriptors — `META-INF/eidos/descriptors.yaml` — with disposition axes, capabilities, and goals. Close to the gallery's `AgentDescriptor` type, but thinner. Goals are sometimes bare strings where the TypeScript expects structured objects with priority and visibility. Fields like `archetype`, `voice`, and `avatar` exist in the TS type but no real YAML exercises them.

Agency has pattern definitions — voting, supervisor, debate — that are almost byte-for-byte what the gallery already had. The gallery literally copied them and prepended a `category:` field. That field is a mosaic invention. Java has only `type`; `category` is how the gallery's view dispatch switch works. The deterministic mapping from `type` to `category` lives entirely in mosaic-core's TypeScript.

The coordination pipeline was the surprise. I assumed nothing produced the gallery's `CoordinationPipeline` format — imperative phases with step/signal/quorum/parallel items. Engine case definitions use a completely different reactive model: capabilities, workers, bindings, milestones. But the projection already exists. `CoordinationPipelineProjection.java` maps the reactive model to the imperative phases format, and `GalleryMcpAdapter.java` serves it via `@McpDomain` — which generates REST, GraphQL, *and* MCP endpoints from a single `@PlatformQuery` annotation. Not MCP-only as I first assumed. The gallery can reach this data over plain REST.

## What the gallery actually needed

With all three data sources reachable via REST, the tempting answer is: fetch live. But the gallery is a static HTML file served by Vite's dev server. Requiring a running backend to preview components defeats the purpose.

The real answer is simpler. Check in YAML fixture files. For patterns that have real agency YAML — voting, supervisor, debate, cognition, summarisation — copy from the source and add `category`. For pattern types that are mosaic inventions with no backend counterpart — governance/judgment, saga, choreography, decomposition, coalition, normative — write realistic domain examples that exercise the full type surface. For the KYC coordination pipeline, keep the curated data with its routing cases and drillDown flags, since those are mosaic presentation concerns the engine projection doesn't produce.

Each fixture carries a provenance header: `# Source: agency/agentic-yaml/src/test/resources/patterns/voting.yaml` or `# Source: curated (no agency YAML fixture for coalition)`. A future reader can tell what's real and what's representative.

## The shape of the change

![Gallery fixture extraction — before and after](images/gallery-fixture-extraction.svg)

Twenty-nine YAML files in `packages/agent-viewer/fixtures/`, organised by domain — eidos descriptors, patterns by category, pipelines, viewer compact variants. The gallery.html dropped from 1735 lines to 902. Every `const xxxYaml = \`...\`` became an `import xxxYaml from './fixtures/path/to/file.yaml?raw'`. The `renderComponentSection` helper, the tab panel builder, the CSS — none of it changed. It already consumed YAML strings; it doesn't care where they come from.

The coordination-diff section was the only structural change. It used inline JS objects, not YAML. Converting those to `parse(diffBeforeYaml)` and `parse(diffAfterYaml)` brought it in line with everything else.

## What this reveals about type ownership

The interesting finding isn't the refactoring. It's the type ownership map that emerged from digging into what's real.

`AgentDescriptor` lives in mosaic but its shape is defined by what eidos produces. `PatternSpec` lives in mosaic and is richer than what agency defines — mosaic adds `category`, and many pattern subtypes exist only as mosaic gallery inventions. `CoordinationPipeline` is a mosaic visualisation model that engine can project into, but the richer details (icons, drillDown, routing icons) are presentation concerns that belong in the UI layer.

The gallery's fictional data exercised more of the type surface than any real YAML does. That's not a problem — it's the gallery's job to showcase what the components can render. But knowing which parts are grounded in real definitions and which are aspirational makes the fixtures more honest than the fiction they replace.
