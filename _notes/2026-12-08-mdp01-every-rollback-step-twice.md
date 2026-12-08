---
layout: post
title: "Every Rollback Step, Twice"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [rollback, idempotency, testing, compliance, desired-state]
series: issue-261-rollback-idempotency
---

# Every Rollback Step, Twice

The desiredstate runtime promises that `deprovision()` is safe to call multiple times. That's a contract defined in desiredstate#289 — but until today, nothing in the ops module verified it. Twenty-one goal files across four domains, each with rollback blocks, and zero tests confirming that calling rollback twice doesn't break things.

The fix is exhaustive. Every goal, every domain, two dimensions: deprovision a resource that was just deprovisioned (already-rolled-back), and deprovision a resource that never existed (already-absent). Both must return success.

![Rollback idempotency coverage across all domains](images/rollback-idempotency-coverage.svg)

## What the tests actually exercise

The test pattern is the same across all four domains: build a `DesiredNode` with the domain's spec type, wire up the domain's `NodeProvisioner` with its existing recording/stub infrastructure, call `deprovision()`, then call it again.

Container was the interesting one. The `PodmanNodeProvisioner` correctly checks `listContainers()` before attempting stop/remove — it won't act on a container that doesn't exist. But the `RecordingPodmanClient` doesn't model state transitions: `removeContainer()` records the removal but doesn't actually remove the container from its internal list. So the second deprovision finds the same container again and tries to stop it twice. The fix: clear the stub's container list between calls to simulate the state transition that a real Podman would perform. The provisioner itself was already idempotent — the stub wasn't modelling reality.

Deployment had a different wrinkle. `TrustPolicyNodeSpec` and `CaseHubApplicationSpec` are classified as HIGH risk by the `DeploymentApprovalEvaluator`, which means deprovision returns `PendingApproval` instead of `Success`. The idempotency test isn't about approval flow — those are orthogonal concerns. Using an `AlwaysAutoApproveEvaluator` isolates the deprovision behaviour from the approval gate. Infra tests already followed this pattern.

## The asymmetric case

Compliance is where rollback gets genuinely interesting. Most goals have symmetric rollback — deactivate, archive, remove. But `audit-logging` is intentionally asymmetric: its rollback deactivates the pipeline but preserves the data. A 365-day retention period stays in place after rollback because SOC2 and GDPR require the audit trail to persist even after the control is deactivated.

The UC10 compliance escalation dimension now asserts this directly: audit-logging has exactly one rollback step (`deactivate-pipeline`), and nothing else. The absence of a data-deletion step isn't a gap — it's the design. When the data-exfiltration-risk situation clears and the PII scanner gets rolled back (2 steps: deregister-service, undeploy), the audit retention stays at 365 days. That asymmetry is what makes the compliance domain's rollback story different from the others, and it's exactly the kind of regulatory constraint that a point-in-time audit tool can't express.

## What comes next

The concurrent and partial-state dimensions — two threads executing the same rollback simultaneously, rollback on a resource in an intermediate state — are deferred to #266. That work is blocked by the desiredstate runtime hardening epic (desiredstate#285), which needs retry, crash recovery, and provision/rollback fencing before those tests can exercise real behaviour rather than stub behaviour.

The next items in the queue are the Phase 3 topology levels: credential change (#263), compliance framework switch (#264), and graceful migration (#265). Those are E2E tests that exercise the runtime rollback path end-to-end — a different layer from the provisioner-level idempotency we verified today.
