---
layout: post
title: "Zombie Plan Items and Binding Scope"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, persistence, adaptation, bug-fix]
---

# Zombie Plan Items and Binding Scope

Two bugs in the planning adaptation layer, both found during the #1446 code review. Same family: the planning model's in-memory state diverges from what's persisted, and cold starts resurrect stale data.

## The displaced-item ghost

When `promoteToCompound` converts a primitive binding into a compound (deeper decomposition), the old plan item gets marked OBSOLETE in memory. But nobody tells the store. After an engine restart, the store hands back the old item with its original RUNNING status — a zombie that the completion evaluator treats as still alive.

The fix mirrors what we'd already done for `replaceCompound` in #1446: change `promoteToCompound` from `void` to `Optional<PlanItem>`, return the displaced item, and let the caller — `DeeperDecompositionHandler` — persist the status change through `planModelStore.updateStatus()`. The pattern keeps the plan model free of store dependencies while giving callers everything they need to maintain persistence consistency.

## Many-to-one binding ambiguity

The second bug is subtler. When a decomposition strategy creates sub-steps, each step names a capability. `resolveBindingName` maps that capability back to a case-definition binding. The problem: if two bindings in different compounds both target the same capability, the resolution picks whichever binding appears first in the definition — arbitrary and potentially wrong.

Consider a case definition with `analyse-financial` and `analyse-legal`, both targeting capability `analyse`. If a decomposition runs inside the `financial-review` compound, the sub-steps should resolve to `analyse-financial`, not to whichever binding the YAML parser happened to encounter first.

![Scoped binding resolution — before and after](images/2026-12-31-scoped-binding-resolution.svg)

The fix: both `DeeperDecompositionHandler.resolveBindings()` and `DefaultPlanAdaptationEvaluator.resolveBindingName()` now accept the adapted compound's scoped binding names as a filter set. When multiple bindings match a capability, prefer the one within the compound's scope. Fall back to global resolution only when no scoped match exists — covering the case where a strategy introduces a capability not originally in the compound.

Both fixes are small — four files, two tests — but they close persistence gaps that would surface only on cold restarts with specific plan topologies. The kind of bug that passes every test in a fresh JVM and fails silently in production.
