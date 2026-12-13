---
layout: post
title: "Thirteen Symptoms, One Cause"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, state-machine, robustness, architecture]
series: issue-1390-planning-robustness
---

# Thirteen Symptoms, One Cause

A robustness audit of the planning module turned up thirteen confirmed defects. Compounds that can never complete. Replanning that corrupts state. Compensation that reports success without running anything. Each finding looked different on the surface. Underneath, they all traced to the same structural flaw.

## The pattern in the gaps

The planning module has eight handlers that transition PlanItem status. Each one was written independently, each one doing its own subset of post-transition work: state event emission, compound completion evaluation, adaptation, CONTEXT_CHANGED dispatch. I mapped all eight against those four effects and the picture was stark.

![Before and after: handler effect consistency](images/transition-protocol-before-after.svg)

Only `PlanItemCompletionHandler` did all four. Every other handler was missing at least one. `SubCaseExecutionHandler` did none of them. The gaps weren't random — they were the exact symptoms the audit found. A human task completing doesn't trigger compound evaluation? That's `PlanItemCompletionApplier` missing compound eval. A gate fault doesn't fire CONTEXT_CHANGED? That's `ActionGateRejectedPlanItemHandler` missing it.

The root cause: there was no defined protocol for what a status transition *means*. Each handler independently decided which effects to run. Some copied from `PlanItemCompletionHandler`, the most complete one. Others were written as minimal consumers of a single event and never acquired the effects they needed.

## The model surprise

Digging into compound completion revealed something I hadn't expected. The `evaluateCompletion` method counts *both* structural children (tracked by definition status) and scoped binding participants (tracked by PlanItem status). These are two parallel tracking systems that were never kept in sync.

YAML-declared compounds have scoped bindings but no structural children — they work. Decomposition-created compounds have both — Primitive children plus scoped bindings for the same logical steps. The dual counting means `evaluateCompletion` requires 2N items to reach terminal for N steps. But nothing in the production code ever transitions Primitive definition status. The tests masked this by hand-transitioning Primitives — the production path could never satisfy the completion predicate.

The fix isn't "drop Primitives" or "drive Primitives from PlanItems." Primitives serve a real purpose — adaptation's `buildCompletedSteps` reads them, snapshots show them, the structural plan is introspectable. The fix is recognising what each tracking system represents. Compound definition status tracks compound lifecycle (driven by `CompoundCompletionEvaluator` when it walks up the parent chain). Primitive definition status is structural metadata. Only compound children and scoped binding PlanItems participate in completion evaluation.

## The effect matrix

The transition service design fell out naturally from this analysis. One service, one protocol. The effects are determined by the transition type, not by the trigger:

- **COMPLETED and FAULTED** get the full protocol: adaptation (try/catch), compound eval, CONTEXT_CHANGED
- **REROUTE** faults suppress compound eval — a replacement PlanItem is imminent
- **FAULT** disposition suppresses CONTEXT_CHANGED — the case is terminal
- **Cascading** (compound termination) suppresses per-child effects — one CONTEXT_CHANGED fires after the entire cascade

The try/catch on adaptation is the PLAN-07 fix. Previously, adaptation ran before compound eval, so a bad adaptation config prevented compound completion entirely. Now adaptation runs first (it may repair the compound via `replaceCompound`), but its failure can't block compound evaluation.

## What's built, what's next

The transition service and its test suite are committed. The next session migrates all eight handlers to delegate to it — mechanical work, same pattern repeated. After that: compound completion semantics (MOfN/FirstWins counting COMPLETED only, unreachability detection), cascading `terminateCompound`, replanning atomicity under a per-case ReadWriteLock, and compensation sourcing from PlanItemStore instead of the evicted plan model.

The interesting question that surfaced late: ESCALATED items are transient — never persisted to the store. The transition service would start persisting them by default. Claude caught this during code review and we added a guard to skip persistence for transient statuses, keeping the PLAN-11 scope clean. A small thing, but exactly the kind of semantic change that slips through when you're focused on the structural fix.
