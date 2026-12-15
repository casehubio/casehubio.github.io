---
layout: post
title: "The Plan That Forgot"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [persistence, planning, hydration, durability, restart]
---

# The Plan That Forgot

The plan model ran flawlessly — until the JVM restarted. Then every compound vanished, every completion index entry evaporated, and human-task completions were silently dropped as "not found." The case kept running, but its plan was empty.

The root cause was deceptively simple. `BlackboardRegistry.getOrCreate()` used `computeIfAbsent` to install a fresh, empty `CaseEntry` on first access. After a restart, whichever code path touched the registry first — typically a context-change evaluation calling `select()` — installed that empty entry. The existing `get()` method had a lazy hydration path that loaded DELEGATED items from the store, but it checked the map first. The empty entry was already there. Hydration never ran.

![BlackboardRegistry hydration before and after](images/plan-model-hydration.svg)

The audit called this PLAN-11. It also flagged two siblings: PERS-F9, where `PlanItemEntity` was missing seven columns (the JPA store hardcoded `PlanItemType.PRIMITIVE` on every read, so compound structure was unrecoverable), and SURF-F7, where `PlanItemRestorer` had its target branches inverted — `HUMAN_TASK` was building a `JudgmentTarget` and `JUDGMENT` fell through to null.

## The CaseInstanceLoader pattern

The fix for case-level rehydration (#1393) had already established the right pattern: load from the store, hydrate externally, then insert the fully-formed object via `putIfAbsent`. If another thread races you, your hydrated object is discarded and the winner's is used. No lock, no race, no empty entry.

Applying the same pattern to `BlackboardRegistry` meant changing the signature — `getOrCreate(caseId, tenancyId)` became `getOrCreate(caseId, tenancyId, definition)` — because hydration needs the `CaseDefinition` to re-derive `requiresMetadata` and compound structure for non-adapted compounds. Three production callers needed migration, all straightforward.

## What actually needed persisting

The in-memory plan model carries around fifteen concurrent data structures. The temptation was to persist all of them. The design split them into three categories: things that must be persisted (compound execution state, adaptation generation, focus, budget, requires thresholds), things derivable from persisted data (the completion index, rebuilt from PlanItem executor names and EventLog subcase entries), and things re-derived from the CaseDefinition (requires metadata, scoped bindings for non-adapted compounds).

That split led to two new JPA entities. `CompoundDefinitionEntity` stores adapted compound runtime state — the compounds created by decomposition, adaptation, or promotion that don't exist in the original CaseDefinition. `PlanModelStateEntity` stores case-level plan state: focus, budget, which requires thresholds have already fired, and whether initial configuration has run. Combined with the ten new columns on `PlanItemEntity`, the plan model is now fully recoverable.

## What code review caught

Five of the six issues the reviewer found were in the hydration path — the most critical code — and none of them were subtle:

The private constructor hardcoded `this.priority = 0`, so the priority parameter in `restore()` was dead code. After restart, every PENDING item had the same priority and dispatch ordering was corrupted. PENDING items were added to `itemsById` but not the agenda queue, making them invisible to dispatch. The hydration code loaded compound records from the store but never processed them — the loaded data was just sitting in a local variable. Focus, budget, and requires state were loaded but only `configured` was actually restored onto the model. And two persistence paths — `persistPlanModelState()` on DefaultCasePlanModel and `markConfigured()` on BlackboardRegistry — both wrote to the same database row with partial state, racing to overwrite each other's fields.

Every one of these would have produced silent, hard-to-diagnose failures in production. A case that restarted would dispatch in wrong order, lose its compound structure, forget its focus, and potentially re-run initial configuration. The code compiled, the basic tests passed, but a reviewer reading the hydration path with fresh eyes caught what the implementer had normalised during the multi-hour session.

## The rename nobody asked for

The spec called for extending `PlanItemStore` with compound and state methods. The decision review pushed back: adding compound methods to something called "PlanItem" Store is deferred tech debt on a shared SPI boundary. So we renamed it to `PlanModelStore` — 91 files, 86 reference updates — and the name now matches what it actually stores. In a pre-release project with no backward compatibility constraints, the cost of a rename is one automated refactor. The cost of a misleading name compounds for years.

The plan model remembers now. That is probably worth more than it sounds.
