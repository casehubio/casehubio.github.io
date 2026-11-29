---
layout: post
title: "Simulating What the Tests Never Saw"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [testing, robustness-audit, restart, jpa, cdi, spi]
series: engine-robustness-audit
---

# Simulating What the Tests Never Saw

[Continued from "Making the Invisible Visible"](2026-11-29-mdp01-making-the-invisible-visible.md)

The robustness audit's cause C — "there is no single way to load a case" — has a specific shape. Four code paths build a `CaseInstance` from the repository. Each restores a different subset of fields. None restores `PropagationContext`. The cross-tenant path restores no context at all. In-memory repositories hand back the live object, so no test ever hits these code paths. After a JPA restart, workers NPE, human decisions vanish, and context snapshots go stale.

The detached copies work from item 1.1 made the in-memory suite a detector for mutation-through-reference bugs. But it couldn't expose rehydration gaps — for that, you need a test that actually loses in-memory state and rebuilds from the database.

## What a restart actually means

A real JVM restart destroys two things: the CDI bean graph (caches, serialisers, registries) and the in-memory event bus state (pending futures, evaluation gates). It preserves one thing: the database. The harness had to simulate exactly this split.

I wanted the simulation behind SPIs, not coupled to specific beans. Two interfaces landed in `common-core`: `EngineLifecycleSimulator` (what tests call) and `StartupRecoveryParticipant` (what observers implement to re-run their recovery logic). Each participant declares a priority matching its `@Observes @Priority(N) StartupEvent` annotation — the simulator sorts and calls them in order.

`DefaultEngineLifecycleSimulator` does three things: calls `EngineResetService.reset()` to sweep all `Resettable` beans, explicitly clears the `CaseInstanceCache`, and re-runs every `StartupRecoveryParticipant` in priority order. Two observers implement the new SPI: `WorkerRecoveryCoordinator` at priority 22 (recovers orphaned scheduled workers from the event log) and `PendingWorkRegistryStartup` at priority 30 (re-registers pending work futures).

![Restart simulation flow](images/restart-simulation-flow.svg)

## The CDI discovery gap nobody knew about

The interesting discovery was accidental. I had the simulator calling `EngineResetService.reset()`, which injects `Instance<Resettable>` via a producer method in `RuntimeBeans` and iterates every `Resettable` bean. The engine has over fifty. When Claude ran the test, the logs said: `Engine reset — clearing 1 stateful components`.

One. Out of fifty.

The problem is in how Quarkus ArC resolves bean types for producer methods. `CaseInstanceCacheImpl` is not an `@ApplicationScoped` class — it's produced by a `@Produces` method in `RuntimeBeans` with return type `CaseInstanceCacheImpl`. CDI spec says the bean types include the return type and all its supertypes, so `Resettable` should be in there. But ArC's build-time bean type computation doesn't expose it. `Instance<Resettable>` never finds it. Same for `SignalRegistry`, `ObservationRegistry`, `CaseEvaluationSerializer` — anything produced by a producer method rather than directly annotated.

The `EngineResetService` has been a no-op for forty-nine of its fifty targets since it was written. Nobody noticed because the only caller was demo replay, which also cleared the repositories — masking the fact that the caches and registries were never touched.

The fix in the simulator is pragmatic: inject `CaseInstanceCache` by its own SPI and call `clear()` explicitly. The deeper fix — making ArC expose all supertypes of producer return values, or switching to `@ApplicationScoped` on the classes directly — is a separate concern.

## H2 in PostgreSQL mode

The JPA repos use `SET LOCAL "casehub.tenancy_id"` on every operation — PostgreSQL-specific SQL for row-level security. H2 doesn't support it. The test profile excludes the production `PersistenceProducers` and replaces it with `H2PersistenceProducers`, which provides a no-op `TenantContextManager`. The H2 database also needed `MODE=PostgreSQL` in the JDBC URL — without it, Hibernate's `drop-and-create` schema generation fails on `JSONB` column types.

The resulting test is two assertions: after `simulateRestart()`, the cache is empty and the case is still in JPA. Phase 3 will build on this — each rehydration fix gets a test that runs a case to a specific state, restarts, and verifies the state survived. The harness is the instrument; the Phase 3 tests are what it measures.
