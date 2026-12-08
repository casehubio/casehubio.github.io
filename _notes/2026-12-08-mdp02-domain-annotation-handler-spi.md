---
layout: post
title: "Domain Annotation Handlers — the Extension Point Annotations Were Missing"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [playbook, tck, parity, annotations, spi, yaml-core]
series: issue-669-playbook-ts-port-parity
---

# Domain Annotation Handlers — the Extension Point Annotations Were Missing

[Previous entry: Plugin Name Derivation and Template Match Dispatch](2026-12-08-mdp01-tck-plugin-and-template-match.md)

The annotation system in yaml-core has had a gap since it was first ported. Annotations get parsed from `#@Name(args)` comments, attached to resolved steps, and then — nothing. Two specific handlers exist: `DecoratorAnnotationResolver` maps `@Timeout`, `@Retry` and friends to decorator keys, and `InjectionResolver` handles `@Inject` for service binding. Everything else just sits on the step's `annotations` array, inert. A domain that defines its own annotations — `@audit(PII)`, `@requires(agent)`, `@compliance(GDPR)` — has no way to process them at runtime.

The platform fixed this with three additions: a `DomainAnnotationHandler` functional interface, an `AnnotationContext` record that carries document-level metadata, and a `Walker.callHandlers()` method that walks the resolved step tree depth-first and fires every registered handler at each annotated step. The TS port now has the same.

## The traversal problem

The interesting part isn't the types — `DomainAnnotationHandler` is a function type, `AnnotationContext` is a two-field interface. The interesting part is making sure `callHandlers` reaches every annotated step in the tree.

A resolved step tree isn't flat. A `block` contains steps. A `parallel` contains steps. A `try-catch-finally` contains three separate step lists. A `match` contains cases, each with its own steps. A `select` contains branches with steps. The traversal has to recurse into all of them.

![Walker.callHandlers traversal through a resolved step tree](images/callhandlers-traversal.svg)

The algorithm is straightforward: for each step, check if it has annotations. If it does, call every handler. Then, based on the step's `kind`, recurse into its children. Leaf steps (plugin, invoke, barrier, quorum, delay, emit-event, control, fused-pipeline, await) have no children — the traversal stops.

The TS port has one structural feature the platform doesn't: template-match dispatch. When a `match` step has a `templateSpec`, the matched handlers and unmatched handler each contain resolved step arrays that could carry annotations. Claude's code review caught this gap — the initial implementation only traversed `step.cases`, silently skipping template-match handler bodies. The fix was five lines, but the bug would have been confusing to debug: annotations inside template-match handlers would simply never reach domain handlers, with no error or warning.

## AnnotationContext — what the handler knows

The handler receives the step itself (and can read its annotations directly) plus an `AnnotationContext` telling it what kind of document this step lives in. The context carries a `documentType` string — `"playbook"`, `"goal"`, `"plugin"`, or `"unknown"` — and a metadata map that callers populate before traversal. The platform's `PlaybookRunnerCore` sets `documentType: "playbook"` and `metadata: { name: playbookName }`.

The TS port doesn't have a `PlaybookRunnerCore` equivalent yet. The TCK runner and the scenario engine are the current execution entry points, and neither wires domain annotation handlers today. That's deliberate — the SPI types and dispatch mechanism exist now, ready for consumers when they arrive. The `UNKNOWN_ANNOTATION_CONTEXT` sentinel serves callers that lack document context.

One detail worth noting: the sentinel is frozen with `Object.freeze`. The platform's `AnnotationContext.UNKNOWN` uses `Map.of()` (immutable by construction). Without the freeze, a consumer mutating `UNKNOWN_ANNOTATION_CONTEXT.metadata` would pollute the shared sentinel for every caller in the process — a classic shared-mutable-state bug that would only surface under specific call ordering.

## Where this sits in the TCK

This closes gap N10 at Level 2 (Basic Patterns). The annotation system now has three layers: parsing (extractor, parser, map), resolution (decorator migration, injection), and dispatch (domain handlers). Twelve tests cover the dispatch layer: handler invocation with context, the UNKNOWN default, unannotated step skipping, traversal into all seven structural container types, multiple handler registration, and an integration test proving annotations flow from raw YAML through `Walker.resolve` into handler dispatch.

The code review also surfaced a pre-existing bug: `Walker.resolveOne` drops annotations on `parallel` steps, hardcoding `annotations: []` where `block` and other container types correctly pass `stepAnns`. Filed as #786 — it affects annotation attachment, not dispatch, so the handler traversal works correctly even with this bug present.
