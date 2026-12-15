---
layout: post
title: "The Loop That Listened Twice"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [evaluation-loop, signals, goals, correctness, phase-2]
series: issue-1392-signal-goal-loop-sema
---

# The Loop That Listened Twice

The evaluation loop in `CaseContextChangedEventHandler` runs every time the case context changes. It evaluates bindings, checks goals, runs observations, fires local rules. It's the heartbeat of a running case. And it had five correctness bugs hiding in plain sight.

The bugs came from the Phase 2 robustness audit — findings tagged LIFE-F15 through F18, ROUT-R-10/R-11, and CORE-F7. Each one was subtle enough to survive in production because the symptoms look like normal operation: a goal event fires again, a signal re-publishes, a rule write quietly vanishes. Nothing crashes. Nothing logs an error. The case just does more work than it should, or silently loses a write.

## The changedKeys race

The most interesting bug was in how `changedKeys` gets computed. The `observations()` method computes which context keys changed since the last cycle, records the current snapshot to history, then hands the changed keys to its observers. The `localRules()` method — called immediately after — computes `changedKeys` again. But `observations()` already recorded the snapshot, so `localRules()` is comparing the current state against itself. The result is always empty. Local rules that watch for key changes never fire.

The fix is obvious once you see it: compute `changedKeys` once at the top of `evaluateAndDispatch`, pass it down to both methods. But the bug is a good example of how sequential mutation of shared state creates invisible coupling. Neither method is wrong in isolation — the problem is entirely in their ordering and the side effect of `computeChangedKeys`, which both reads and writes the last-snapshot cache in a single call.

## Ghost goals

Goal evaluation had no memory. Every cycle, `goals()` re-evaluated every goal condition. If a goal's condition was still true (which it usually is — goal conditions don't typically become false once reached), it fired `GoalReachedEvent` again. The handler wrote a duplicate `EventLog` entry and re-ran `evaluateCompletion`. The completion logic is idempotent, so nothing broke — but the event log accumulated duplicates, and downstream listeners did redundant work.

The fix is an in-memory `Set<String>` on `CaseInstance`. Once a goal fires, it's added to the set and skipped on subsequent cycles. On restart the set is empty, so the first cycle re-fires — harmless, since completion evaluation queries the full event log and is idempotent by design.

## Phantom publishes

Three code paths published `CaseContextChangedEvent` without checking whether anything actually changed. Bulk signals used `setAll` then always published. Context signals (from `SignalTarget` bindings) set values then always published. Local rule writes always published after batched writes. The single-signal and typed-signal paths already had diff guards via `applyAndDiff` — the others didn't.

Each phantom publish triggers a full evaluation cycle. In a case with many bindings, that's binding evaluation, goal checking, observation, local rules, and convergence detection — all for a context change that changed nothing. The fix is the same pattern the single-signal path already uses: capture the WORKING layer before writes, compare after, skip the publish if equal.

## The snapshot that ate rule writes

`localRules()` wrote batched rule outputs to `contextSnapshot` — a deep copy created by `CaseContextImpl.snapshot()`. The writes went to the copy, not to `caseInstance.getCaseContext()`. If the case was persisted or recovered before the re-published event completed another cycle, the writes vanished. The same code path that creates `contextWrite` entries on bindings (line 542 of the same handler) writes to the live context correctly. The inconsistency was the bug.

## Binding resilience

The binding filter loop evaluated `cct.getFilter()` and `binding.getWhen()` without any per-binding exception handling. One malformed JQ expression — a syntax error in a YAML definition — would abort evaluation for all subsequent bindings in the same cycle. The observations and local rules loops already had per-agent try/catch. The binding loop didn't. Now it does, with the expression type and text included in the warning so the authoring mistake is visible in the logs.

## The plan items that weren't

A separate verification issue turned up two plan items from the planning robustness work that never got implemented. PLAN-09 specified resolving capability names to binding names in the adaptation evaluator — the build side was passing binding names as capability names, and the apply side was treating capability names as binding names. When the two match (which they almost always do in practice), it works. When they diverge, the adaptation silently wires to the wrong binding.

PLAN-10 specified a dispatch budget pre-filter in `PlanningStrategyLoopControl.filterAndIndexForDispatch`. Without it, all eligible bindings attempt CAS to mark their PlanItems as RUNNING, even when the case's `maxConcurrentDispatches` limit is already reached. The downstream handler independently enforces the budget, but by then the PlanItems are already marked RUNNING — a status/dispatch mismatch that the case has to reconcile later.

Both are now implemented. The capability resolution uses the existing `findBindingsByCapability` lookup in both directions. The budget pre-filter counts active items before the loop and caps admissions, matching the enforcement logic already present in the downstream handler.
