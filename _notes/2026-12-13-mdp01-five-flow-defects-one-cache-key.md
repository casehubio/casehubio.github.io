---
layout: post
title: "Five Flow Defects, One Cache Key"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [flow, wiring, cdi, validation, robustness-audit]
---

# Five Flow Defects, One Cache Key

The November robustness audit surfaced twenty findings in the integration/support slice. Five of them — the flow wiring cluster — traced back to a single architectural mistake: the Serverless Workflow SDK caches `WorkflowDefinition` objects by `(namespace, name, version)`, and we were handing every doc-less `do:` worker the same synthetic document: `generated/generated/1.0.0`.

The consequence was silent. Worker B would run Worker A's steps and return A's output. No error, no log, no exception. The cache key matched, `computeIfAbsent` returned the first entry, and the second worker's definition was never constructed.

Triage modifications had the same problem from a different angle. `PlaybookTriageModificationApplicator` creates a modified `Workflow` with the same document metadata as the original. The SDK cache can't tell them apart, so the modification is silently discarded.

## The wiring gap beneath the cache

The cache collision was the most dangerous finding, but the deeper issue was that the flow module's CDI wiring relied on side effects that never fired. The three `casehub:*` callable dispatchers — `dispatch`, `judgment`, `agent` — were registered inside `@Produces` methods in `FlowBeans`. CDI producers are lazy. Nothing in production code injected the produced beans, so ArC was free to remove them. Even if retained, the registration would only happen on first injection — which never came.

`CasehubFlowContext.init()` was called from one of those lazy producers. `CasehubCallableTaskBuilder` — loaded via ServiceLoader, outside CDI — called `CasehubFlowContext.callableRegistry()` and got an `IllegalStateException` because init had never run.

The pattern was: build it, wire it in a producer, test it by injecting the bean directly in a `@QuarkusTest` (which forces creation), and never notice that nothing in production triggers the same path.

## What we changed

![Flow wiring before and after](images/flow-wiring-before-after.svg)

**Per-worker document identity.** `FlowWorkerFunctionProvider` now generates `namespace=casehub, name=<workerName>, version=1.0.0` for doc-less workflows. The YAML converter injects a `_workerName` field into the raw node before calling the provider. For triage-modified variants, `PlaybookTriageModificationApplicator` appends a modification hash to the version — `1.0.0-3fa2b1c` — so the modified definition gets its own cache slot.

**Eager startup registration.** A new `FlowDispatcherStartup` class observes `StartupEvent` at priority 100 (before YAML registration at 200). Its `@Inject` fields force CDI to create all three dispatcher beans, triggering their `register()` calls. `CasehubFlowContext.init()` now runs here instead of as a producer side effect.

**CDI discovery over producers.** We removed the `FlowWorkerFunctionProvider` and `FlowWorkerFunctionHandler` producers from `FlowBeans`. Both classes already had `@ApplicationScoped` on their class declarations — the producers were creating duplicate beans while bypassing the `@Inject` constructor. Without the producer, `FlowWorkerFunctionHandler` gets its 4-arg constructor, which injects `Instance<TriageModificationProvider>`. Triage support is no longer silently off.

**Load-time validation.** `FlowDefinitionValidator` walks the workflow's task tree at definition load and validates every `casehub:*` call name against `CallableDispatchRegistry`. JQ expressions in `inputProjection` and `outputProjection` are pre-compiled. A typo like `casehub:dispatc` now fails definition load instead of silently failing at first execution.

**Null guards.** `caseInstanceCache.get()` in both `CasehubAgentDispatch` and `CasehubDispatch` can return null on a cache miss. Previously that was an NPE three lines later. Now it's an `IllegalStateException` naming the missing case ID.

## The test gap that let this through

The existing test for flow wiring — `FlowWorkerIntegrationTest` — injected `CasehubDispatch` and asserted it was non-null. That forced CDI to create the bean, which triggered registration. The test proved the bean *could* be created, not that anything in production *would* create it. A `@QuarkusTest` that checks CDI wiring by injecting the bean is testing a different path from the one production follows.

The expanded test suite now verifies: two doc-less workers produce independent definitions, all three dispatchers are registered at startup, `PlaybookWorkerFunctionProvider` is CDI-discoverable, and the `FlowWorkerFunctionHandler` is CDI-injected with its 4-arg constructor.

The broader lesson from the audit: when a feature is wired through a CDI producer side effect, test it by checking the downstream behaviour (is the dispatcher registered? does a flow with `call: casehub:dispatch` actually dispatch?) — not by injecting the bean and checking it's non-null.
