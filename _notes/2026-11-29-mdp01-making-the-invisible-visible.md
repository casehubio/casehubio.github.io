---
layout: post
title: "Making the Invisible Visible"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [testing, robustness-audit, failure-injection, cdi-wiring, rest]
series: engine-robustness-audit
---

# Making the Invisible Visible

The robustness audit found ~200 defects across eleven code reviews. The surprising thing wasn't the count — it was that all 1,585 tests passed. The tests weren't wrong. They were blind.

Three things made the test suite unable to see the defects: in-memory repositories returning live objects (already fixed in Phase 1 item 1), no test ever booting CDI and checking that strategy beans were actually discoverable, and the REST test double ignoring query path arguments entirely. Each blindness was independent, and each required its own instrument.

## The wiring nobody checked

`EngineStrategyResolver` registers twenty strategy type families at boot — matching, routing, escalation, verification, context stores. Any one of these can fail silently if the bean isn't indexed, doesn't have a CDI annotation, or gets pruned at build time. `SubsumptionMatchStrategy` turned out to be exactly this: defined, documented, never produced as a CDI bean. A user writing `candidateMatching: "subsumption"` in their YAML would get a runtime exception, and no existing test would catch it.

The wiring smoke test injects `StrategyResolver` and verifies every type family has at least one implementation. It also confirms both bootstrap registrars — `CaseHubClassRegistrar` and `CaseYamlRegistrar` — are live CDI beans. The callable test lives in the flow module because that's where `casehub:dispatch`, `casehub:judgment`, and `casehub:agent` get their producer methods; CDI proxies are lazy, so the test forces eager creation before checking the registry.

## The path the test double swallowed

`TestCaseHubRuntime.query()` takes a `caseId` and a `path`. It ignores the path and returns the full context map. This means the REST endpoints for context-path queries have never been tested against the real engine. When we wired the REST test to `CaseHubRuntimeImpl`, the first call — `runtime.query(caseId, ".")` — threw `ArrayIndexOutOfBoundsException`. The root-path parser doesn't handle `"."`. That's a Phase 6 fix, but the test now proves the endpoint hits the real runtime by asserting the 500 that the test double hid.

![Phase 1 Test Harness Layers](images/test-harness-layers.svg)

## Failure injection without ceremony

The handler failure-path tests that Phase 2 needs have a prerequisite: a way to make a repository throw on the Nth call. The `FailureInjector` is a CDI bean that holds armed operations. When not armed — which is the default — `checkOrThrow()` is a map lookup that returns immediately. The existing test repositories (`TestCaseInstanceRepository`, `TestEventLogRepository`) now call `checkOrThrow()` on every write method. All 1,585 existing tests still pass unmodified; the injector is transparent until a test explicitly arms it.

The API is intentionally minimal: `failAfter("CaseInstanceRepository.save", 2)` lets the first two saves succeed and throws on the third. `failAlways()` for immediate failure. `reset()` in `@BeforeEach`. `FailureInjectionException` as a distinct type so handler tests can distinguish injected failures from real bugs. The `FailurePoints` constants class prevents typos in operation names.

Phase 2 can now write a test that starts a case, arms `CaseInstanceRepository.save` to fail after the initial save, triggers a worker completion, and asserts that the case transitions to FAULTED — not silently stuck in RUNNING with an error in the log.
