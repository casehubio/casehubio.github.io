---
layout: post
title: "Testing the Failure You Declare"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [rollback, testing, resilience, desiredstate, deployment]
series: issue-266-rollback-failure-resilience
---

# Testing the Failure You Declare

The rollback path now has goal YAML, idempotency tests, and structural cascade verification. What it doesn't have is any evidence that the system handles failure during rollback itself. A deprovision that always succeeds isn't resilient — it's untested.

The desiredstate runtime landed six hardening issues (#286–#292) over the past week: failure propagation, rollback-specific lifecycle states, per-step CloudEvents, retry with exponential backoff, crash recovery via checkpointing, and provision-vs-rollback fencing. All closed. The runtime is hardened. But the ops provisioners that plug into that runtime have never been subjected to failure conditions.

## The boundary question

The interesting design question was: what should the ops module test that the desiredstate module doesn't already cover?

The desiredstate module has its own test suite for each runtime mechanism — `ReconciliationLoopFencingTest` proves the `ReentrantLock` serialises rollback and reconciliation. `ReconciliationLoopRollbackCheckpointTest` proves crash recovery works. `NodeStepExecutor` has tests for `deprovisionWithRetry` with exponential backoff and timeout. Retesting those from the ops side would just be retesting the runtime.

What the ops module owns is the provisioner contract boundary. The runtime calls `NodeProvisioner.deprovision()` and expects it to: return `Success` or `Failed` honestly, be safe to call again after failure (idempotency under retry), not corrupt state under concurrent access, and clean up its own tracking data (spec hashes) so that re-provisioning detects the right drift state.

That's the test surface.

![Rollback test coverage layers](images/rollback-test-layers.svg)

## What we built

Two changes. First, `FailableNodeProvisioner` — the test double used across topology tests — could only fail provisions. We added `failDeprovision(nodeId, times)` mirroring the existing `failNode()` pattern. Same `ConcurrentHashMap<String, AtomicInteger>` budget mechanism, same `getAndDecrement()` check. A concurrent test proves the atomic budget works under contention: two threads race to deprovision the same node with budget=1, exactly one gets `Failed`.

Second, `DeploymentRollbackResilienceTest` — eight test methods exercising the deployment provisioner under failure conditions:

| Category | What it proves |
|----------|---------------|
| Partial failure | Absent resource returns Success. Deprovision after provision, then deprovision again — both succeed. Three different node types deprovisioned independently, no cross-contamination. |
| Concurrent safety | Two threads deprovision the same node simultaneously — both complete. Concurrent provision and deprovision on the same node — no `ConcurrentModificationException`, no corrupted state. |
| Observability | Spec hash is cleared after deprovision, so the drift checker correctly reports "drifted" on re-read. Re-provision after deprovision re-records the hash. |

The concurrent tests use `CyclicBarrier` for deterministic thread coordination — no `Thread.sleep`, no flaky timing assumptions.

## The handlers don't fail

An interesting discovery during code review: six of the eight deployment handlers always return `DeprovisionResult.Success`. The agent handler removes provider configs. The channel handler deletes by ID. The endpoint handler deregisters. None of them throw or return `Failed` even when the resource is absent — they're silently tolerant.

This is correct behaviour for the idempotency contract: deprovision on an absent resource should succeed. But it means the `Failed` path through `DeploymentNodeProvisioner` is essentially unreachable with the current handler implementations. The failure path is exercised at the `FailableNodeProvisioner` level instead, where the budget mechanism can inject failures that the real handlers can't produce.

If a handler later gains the ability to fail — a network call to an external registry, a Podman API timeout — the resilience test infrastructure is already in place. The provisioner contract is proven; the handlers just need to honour it.

## What this opens up

The test layers now stack cleanly: structural correctness (goal YAML), contract compliance (idempotency), failure resilience (this work), and runtime mechanics (desiredstate). Each layer trusts the one below it and tests its own boundary. When the topology tests eventually exercise rollback through the full reconciliation loop — crash recovery, fencing, the whole pipeline — they'll be testing integration, not re-proving the provisioner contract.
