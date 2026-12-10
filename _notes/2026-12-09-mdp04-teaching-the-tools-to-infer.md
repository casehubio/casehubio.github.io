---
layout: post
title: "Teaching the Tools to Infer"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [text-normalisation, json-schema, codegen, plugin-generator, yaml-test]
---

# Teaching the Tools to Infer

Three changes to platform today, all variations on the same theme: machinery that was correct but dumb, now made smarter. A schema that accepted anything when it knew the type. A test assertion that required exact string matching when normalisation was available. A code generator that made the developer spell out what it could have worked out itself.

## Normalised Matching in Playbook Tests

The `contains:` assertion in the YAML test engine does raw `String.contains()` — case-sensitive, format-sensitive, brittle. STT outputs vary between engines and model versions. A test asserting `contains: "7,429"` breaks when the STT engine returns `TX-7429`.

`contains-normalised:` runs both sides through the `TextNormaliser` SPI before comparing. The default is `CaseFoldingTextNormaliser` — simple lowercase. But the design is pluggable: a CDI bean re-registers the matcher at startup with whatever `TextNormaliser` the container provides. When connectors ships a richer normaliser — one that strips formatting, normalises identifiers, handles STT-specific quirks — playbook tests pick it up automatically.

![Matcher normalisation flow](images/matcher-normalisation-flow.svg)

The interesting constraint was wiring a CDI-provided service into a static matcher registry. `MatcherRegistry` uses a `ConcurrentHashMap` behind `NamedHandlerRegistry`. The static initialiser registers the case-folding default. `NormalisedMatcherRegistrar` observes `@Initialized(ApplicationScoped.class)` and re-registers with the injected normaliser — `ConcurrentHashMap.put()` overwrites atomically, and `resolve()` delegates through `dispatch()` on each call, so it always picks up the latest handler.

## Schema Truthfulness

The playbook document schema had `additionalProperties: true` as a safety net, but four decorator entries — `at`, `on-complete`, `priority`, `resource` — had no type constraints at all. The runtime `StepSchemaComposer` already knew the types: `at` is a oneOf (string, array of strings, or an object with `metric` and `mode`), `priority` is an enum of three values, `on-complete` is a step array, `resource` is a string. The static schema just hadn't kept up.

The fix is mechanical: align each entry with what `StepSchemaComposer` produces. But the audit turned up something worth noting — the remaining six unconstrained decorators (`on-failure`, `on-success`, `semaphore`, `transform`, `transition`, `trigger`) are intentionally loose in the runtime too. The schema now matches the runtime for all 32 decorator keys. No over-constraining, no under-constraining.

## Plugin Generator: Routing Parameters by Inference

When `@GeneratePlugin(spi = X.class)` bypasses AST inference, it also loses the ability to detect routing parameters — the parameters used for SPI resolution that shouldn't be required fields on the generated plugin. The workaround was `optionalParams = {"voice", "language"}`, which duplicates information the generator already has access to.

![Routing parameter inference](images/routing-param-inference.svg)

The fix: when `spi` is specified, resolve the SPI type (TypeElement first for source-level visibility, Jandex fallback for dependency JARs), find the target method (by `spiMethod` attribute or connector method name match), and diff the parameter lists. Parameters on the connector method but not on the SPI method are routing parameters — they go to `effectiveOptionalParams` automatically.

The dual-path resolution (TypeElement + Jandex) matters because the SPI might be compiled alongside the connector (same compilation unit, available via `processingEnv.getElementUtils()`) or packaged in a dependency JAR (only available via Jandex index). TypeElement is authoritative when available because it has real parameter names from source. Jandex parameter names depend on the `-parameters` compiler flag — when they're synthetic (`arg0`, `arg1`), inference skips gracefully rather than producing wrong results.

Three features, one pattern: machinery that stops asking the developer to repeat what it could figure out.
