---
layout: post
title: "Walking the Sealed Tree"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [yaml-step-runtime, annotations, sealed-interfaces, visitor-pattern]
---

# Walking the Sealed Tree

CaseHub's YAML playbook annotations — `#@audit`, `#@timeout`, `#@retry` — attach to individual steps during resolution. Walker resolves nested structures correctly: annotations on a step inside a `block:` or `try:/catch:` reach the right `ResolvedStep`. But there was no way for external code to *process* those annotations after resolution. Handlers that need to audit, validate, or react to annotated steps had no entry point.

The fix is two pieces: a `DomainAnnotationHandler` SPI and a `Walker.callHandlers()` method that walks the resolved step tree.

## The sealed hierarchy does the work

`ResolvedStep` is a sealed interface with 15 permitted variants. Seven are structural containers — they hold child steps. Eight are leaves. The exhaustive `switch` in `callHandlers` means the compiler catches missing variants at compile time. Add a new step type to the `permits` clause and the switch forces you to decide how to walk it.

```java
public static void callHandlers(List<ResolvedStep> steps,
        List<DomainAnnotationHandler> handlers, AnnotationContext context) {
    for (ResolvedStep step : steps) {
        if (!step.annotations().isEmpty()) {
            for (DomainAnnotationHandler handler : handlers) {
                handler.handle(step, context);
            }
        }
        switch (step) {
            case BlockStep s -> callHandlers(s.steps(), handlers, context);
            case ParallelStep s -> callHandlers(s.steps(), handlers, context);
            case TryCatchFinallyStep s -> {
                callHandlers(s.trySteps(), handlers, context);
                // ... catchSteps, finallySteps
            }
            case MatchStep s -> {
                for (var c : s.cases()) callHandlers(c.steps(), handlers, context);
            }
            // ... SelectStep, RaceStep, IfElseStep
            case PluginStep s -> {}
            case InvokeStep s -> {}
            // ... other leaves
        }
    }
}
```

This is a visitor, but without the Visitor pattern's ceremony. No accept methods, no double dispatch, no abstract base class. The sealed `switch` gives the same exhaustiveness guarantee with less indirection.

![callHandlers depth-first tree walk](images/2026-12-01-callhandlers-tree-walk.svg)

## AnnotationContext: telling handlers where they are

A handler processing `#@audit` on a step might behave differently inside a goal definition versus a playbook. The step itself doesn't know — it's a resolved data structure, stripped of its document origin.

`AnnotationContext` carries that provenance:

```java
public record AnnotationContext(String documentType, Map<String, Object> metadata) {
    public static final AnnotationContext UNKNOWN =
        new AnnotationContext("unknown", Map.of());
}
```

Callers pass `new AnnotationContext("playbook", Map.of("name", "onboarding"))` or `AnnotationContext.UNKNOWN` when they don't have document context. The 2-arg `callHandlers` overload delegates with `UNKNOWN`, so existing callers don't break.

The key design choice: context lives on the handler call path, not threaded through `Walker.resolve()`. Resolve doesn't use it. Adding a parameter to six overloads for a value that passes through untouched is pollution.

The handler infrastructure is ready. Consumer repos — goal parsers, plugin parsers, the engine — can now implement `DomainAnnotationHandler` and register handlers for annotation-driven cross-cutting concerns: audit trails, compliance tagging, capability gating. The sealed hierarchy ensures they won't silently miss a new structural container when one gets added.
