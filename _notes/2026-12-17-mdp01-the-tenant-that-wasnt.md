---
layout: post
title: "The Tenant That Wasn't"
date: 2026-12-17
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [persistence, datastore, multi-tenancy, scheduler, restart-survival]
series: issue-1398-durable-scheduler-datastore
---

# The Tenant That Wasn't

The persistence-datastore module has been silently dropping events since it was written. `updateStateAndAppendEvent` delegated to `update()` and threw the `EventLog` away. No error, no warning — the method signature accepted an event and did nothing with it. After a restart, cases looked intact but their history was gone.

That was PERS-F3 from the November audit. The fix was straightforward in concept — append the event, refresh the snapshot, map the missing fields — but the design question underneath was more interesting: should the DataStore module stand alone as a production persistence option, or should it remain a lightweight alternative that depends on JPA for event storage?

I chose standalone. If someone picks DataStore persistence, they shouldn't also need to wire JPA just for events. The DataStore SPI already has everything needed — `insert`, `query`, `count` — and the EventLog schema is a simple document collection. So we built `DataStoreEventLogRepository` from scratch: full `EventLogRepository` and `CrossTenantEventLogRepository` coverage, startup counter initialization from `max(id)` to survive restarts, tenant-scoped and cross-tenant query paths.

## The tenant isolation problem

The interesting constraint showed up during the design review. The DataStore SPI is tenant-scoped by design — every `DataCollection` method requires a `DataContext(tenantId, appId)`, and both SQLite and InMemory implementations filter all queries by that tenant. There is no wildcard query. No cross-tenant scan.

But startup recovery needs `findNonTerminal` — give me every non-terminal case across all tenants. The event log needs cross-tenant queries for `findSubmittedWorkWithoutCompletion`. And the startup counter needs to see the global `max(id)` regardless of which tenant holds the highest value.

The solution was to not fight the SPI. All engine data goes under a single synthetic system tenant — `DataContext("__engine__", "engine")`. Real tenant isolation happens one layer up: a `tenancyId` field in the JSON data, with `Filter("tenancyId", EQ, id)` added to tenant-scoped queries and omitted from cross-tenant ones.

![Synthetic system tenant pattern](images/synthetic-tenant-pattern.svg)

This mirrors exactly how `InMemoryCaseInstanceRepository` works — one global `ConcurrentHashMap`, tenant filtering in Java. The DataStore version just moves the filtering to the query layer. No SPI changes, no special tenant modes, no wildcard support needed.

## The CDI return type trap

The code review caught a startup-blocking bug I missed entirely. `PersistenceDataStoreBeans` declared producer return types as the SPI interfaces — `EventLogRepository`, `CaseInstanceRepository`. In CDI, a producer method's bean types come from the declared return type and its supertypes only. Since `CrossTenantEventLogRepository` is not a supertype of `EventLogRepository` (they're unrelated interfaces), `@Inject CrossTenantEventLogRepository` could never be satisfied.

The in-memory module already had the correct pattern — it declares concrete return types (`InMemoryCaseInstanceRepository`), so CDI sees all implemented interfaces. A two-line fix, but it would have been a startup `UnsatisfiedResolutionException` the first time anyone tried to use the DataStore module as the sole persistence backend.

## What else shipped

The mapper now persists everything the JPA backend does: `pendingActionGate`, `propagationContext`, `reachedGoalNames`, and full `CaseMetaModel` fields including `dsl` and `definition`. Records are self-contained — no registry lookup needed at read time, which matters during restart recovery when the registry may not be populated yet.

Optimistic locking works through the DataStore's `_version` system field. The old user-data `version` field was removed from `toRecord` — it was a stale shadow of `_version` that served no purpose.

On the scheduler side, `DbSchedulerLifecycle` now accepts a `casehub.scheduler.dbscheduler.datasource-name` config property. Set it to a Quarkus-managed datasource name and db-scheduler uses that instead of its hard-coded in-memory H2. The H2 fallback remains for backward compatibility, with a startup `WARN` that timers won't survive a restart. A separate guard logs a warning when Quartz is configured with `store-type=jdbc-cmt` but `clustered=false` — a misconfiguration that causes double-firing on multi-node deployments.

The DataStore module is now a first-class persistence option. Whether anyone actually uses it over JPA remains to be seen — but the audit finding that started this was about silent data loss, and that's fixed regardless of which backend ships.
