---
layout: post
title: "The Audit Trail That Stopped at the Door"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [annotations, step-runner, yaml, observability]
---

# The Audit Trail That Stopped at the Door

The `#@` annotation system already does most of the work. `AnnotationExtractor` pulls annotations from YAML comments. Walker resolves them onto `ResolvedStep` records. By the time a step reaches `CatalogStepRunner`, its `annotations()` accessor returns a fully populated `List<Annotation>` — including `#@audit("PII access")` if someone wrote one.

But `CatalogStepRunner` never looked. It had the step, it had the result, and it threw the annotations away.

![Annotation flow before and after](images/2026-12-01-mdp04-audit-flow.svg)

The fix was small: after executing the action, check for an `audit` annotation and merge its label into `Result.Success.executionMetadata`. The key question was where to put the data. `Result` is a sealed interface in `yaml-plugin-api` — zero-dep, J2CL-safe, consumed by every plugin author. Adding a dedicated `auditLabel` field would couple the plugin API to annotation semantics it doesn't need to know about. But `Result.Success` already carries an `executionMetadata` map for exactly this kind of post-execution enrichment. A well-known key (`casehub.step.audit`) in that map gives consumers access without touching the type hierarchy.

One constraint surfaced during testing: `Map.copyOf()` rejects null values, and `Annotation.stringArg(0)` returns null when the annotation has no arguments — just bare `#@audit` with no label. The enrichment now falls back to an empty string. Small detail, but the kind that breaks things silently if you miss it.

The issue also called for OTel span attributes, but the codebase has no OpenTelemetry infrastructure at all — no dependency, no spans, no instrumentation. `StepExecutionListener` with its `beforeStep`/`afterStep` hooks is the natural integration point for that, and audit data is now accessible through `executionMetadata`, so a future OTel listener can read it without reaching back into `ResolvedStep.annotations()`. That's a separate piece of work.

The downstream consumer that motivated this — desiredstate's `ReconciliationEventEmitter` — wanted audit labels in CloudEvents. Without this change, it would have had to reach back into resolved steps after execution to scrape what the step runner should have already surfaced. Now it reads one key from the result.
