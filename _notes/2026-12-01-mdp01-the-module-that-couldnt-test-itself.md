---
layout: post
title: "The Module That Couldn't Test Itself"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [testing, modules, build, agency-core]
---

# The Module That Couldn't Test Itself

agency-core holds 509 source files. It had 76 tests. The other 275 tests for its code lived in the `agency` module — a module with exactly two source files of its own.

This happened gradually. agency-core was extracted as the framework-neutral layer: no CDI, no Spring, just POJOs. The tests stayed behind in agency because that's where the test infrastructure already was — the Mockito setup, the qhorus testing harness, the engine test fixtures. Moving the code without moving the tests was faster. And it worked: the tests exercised agency-core through its public API, they just did it from outside the module.

The cost was invisible until it wasn't. `mvn test -pl agency-core` ran 76 tests and reported green. That green was a lie — it covered a fraction of the module's behaviour. The real test suite required installing agency-core to the local Maven repo first, then running agency's tests against the installed jar. A stale jar meant stale tests. We documented the workaround in the contributor guide rather than fixing the problem.

## What made this awkward

The move wasn't a rename. agency-core needed 15 test-scoped dependencies it had never declared — Mockito, Awaitility, qhorus-testing, engine-testing, the neocortex in-memory stores, OpenTelemetry SDK testing. These are heavy dependencies, and they had to stay firmly test-scoped. If any leaked into the published POM, every consumer of agency-core would inherit them transitively.

Two test files existed in both modules with the same fully-qualified name: `AgentInvokerTest` and `RoundRobinRoutingTest`. Both pairs turned out to be the same tests at different stages of evolution — the agency versions had grown to cover more cases while the agency-core originals stagnated. We deleted the originals.

Three test files needed to stay in agency: the `AgencyBeans` wiring test (tests CDI producers that only exist in agency), `RepositoryHygieneTest` (guards the repo structure), and `RoutingSignalAssemblerTest` (tests an engine-api type that agency integrates with). Everything else moved.

![Before and after the test move](images/test-move-before-after.svg)

## The stale jar problem dies here

The contributor guide used to say: "Tests in agency run against the installed agency-core jar. After changing agency-core, run `mvn -o install -pl agency-core -DskipTests` before running tests." That sentence is gone now. `mvn test -pl agency-core` exercises the full surface. No jar installation step, no stale artefact risk, no misleading green builds.

The build also got cleaner in the other direction. agency's POM lost 12 test-scoped dependencies it no longer needs — qhorus, engine, awaitility, OpenTelemetry SDK, the neocortex stores. It keeps junit, assertj, and mockito for its three remaining tests.

This is one of those changes where the diff is enormous and the design decision is trivial. The right answer was always "tests belong with the code they test." The only question was whether the dependency setup would trip the enforcer plugin. It didn't.
