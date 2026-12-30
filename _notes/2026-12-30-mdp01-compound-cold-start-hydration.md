---
layout: post
title: "The Persistence Trap in Compound Cold-Start Hydration"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, hydration, cold-start, compounds]
---

# The Persistence Trap in Compound Cold-Start Hydration

CaseHub's plan model has two kinds of compounds: adapted ones that have been modified at runtime and stored as `CompoundDefinitionEntity` rows, and non-adapted ones that live only in the original CaseDefinition YAML. On cold start, `BlackboardRegistry.getOrCreate()` restores adapted compounds from the database — but non-adapted compounds were simply missing.

The existing design relied on `CompoundBlackboardPlanConfigurer.configure()` to register them on the first planning loop. That worked when `configured=false` — the configurer runs, registers everything, and life goes on. But once a case has been through its first planning loop, `configured=true` gets persisted in the state record. On cold start, that flag is restored, `markConfigured()` returns false, and the configurer never runs again. Non-adapted compounds are permanently absent from the plan model.

![Before and after cold-start hydration](images/2026-12-30-compound-hydration-before-after.svg)

## The obvious fix that would have made it worse

The first instinct was straightforward: call `registerDefinition()` for non-adapted compounds during hydration. It populates all the right index structures — `definitions`, `definitionStates`, `childrenIndex`, `parentIndex` — exactly what we need.

The adversarial decision review caught the trap. `registerDefinition()` calls `persistCompound()` unconditionally. That writes `CompoundDefinitionEntity` rows for every compound it registers. For non-adapted compounds, this violates a core invariant from the #1395 plan model durability work: only adapted compounds have entity rows.

The damage is subtle and delayed. On the *first* restart after the fix, everything looks fine — the non-adapted compounds are registered, the plan model is complete. On the *second* restart, those spurious rows appear in `compoundRecords`. The hydration path restores them from the database instead of from the CaseDefinition. But `CompoundDefinitionRecord` doesn't store entry/exit conditions or `Participation` values on scoped bindings. Those fields are silently lost. Forever.

![Two hydration paths — same index structures, different sources](images/2026-12-30-compound-hydration-data-flow.svg)

## Persist-free restoration

The fix introduces `DefaultCasePlanModel.restoreDefinition(CompoundDeclaration cd)` — a method that does everything `registerDefinition()` does *except* call `persistCompound()`. It populates all index structures with full fidelity from the CaseDefinition: completion semantics, dispatch mode, planning strategy, entry/exit conditions, scoped bindings with their `Participation` values.

A shared factory method `PlanItemDefinition.Compound.fromDeclaration(CompoundDeclaration cd)` handles the YAML-to-runtime conversion. It lives on the target type rather than on the configurer — `PlanItemDefinition` is a pure record type, while `CompoundBlackboardPlanConfigurer` is a CDI application bean. Infrastructure depending on application-layer components inverts the dependency direction.

## Deterministic compound IDs

A subtlety the review surfaced: `CompoundDeclaration` has no `id` field. The `Compound.Builder` defaults to `UUID.randomUUID()`. Without a fix, each cold start generates a different UUID for the same logical compound, corrupting every index structure keyed by compound ID.

The solution is `UUID.nameUUIDFromBytes(name.getBytes(UTF_8))` — deterministic from the compound name, stable across restarts, collision-resistant within the name-uniqueness guarantee already on `CompoundDeclaration`. This also means compounds created via the configurer path (first-ever case creation) now get deterministic IDs from the start, which is strictly better for the adapted-compound matching on subsequent restarts.

## State inference

One more piece: when a non-adapted compound is restored during cold start, its execution state defaults to PENDING. But if the compound was already activated before the restart — if any of its scoped bindings have plan items with status other than PENDING — it needs to be RUNNING.

Re-evaluating the entry condition won't work. Entry conditions gate initial activation, not re-activation. A compound with an event-triggered entry condition that depends on a transient signal (fired once, won't re-fire) would be permanently stuck at PENDING without this rule.

`restoreDefinition()` applies the state inference: iterate scoped bindings, check `latestByBinding` for active plan items, force the compound to RUNNING if any are found.

## A pre-existing round-trip bug

The review also uncovered a pre-existing issue in the adapted-compound path: `persistCompound()` stores `completion().toString()` which produces Java record format (`All[]`, `MOfN[m=3]`), but the parser expects `"ALL"`, `"M_OF_N:3"`. Adapted compounds with non-ALL completion semantics silently revert to ALL on cold start. Filed as [#1474](https://github.com/casehubio/engine/issues/1474) — out of scope for this change but worth fixing soon.
