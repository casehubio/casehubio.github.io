---
layout: post
title: "The Cascade You Declare"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [rollback, structural-dependency, cascade, topology, compliance, desired-state]
series: issue-262-uc09-uc10-rollback
---

# The Cascade You Declare

The desiredstate goal API has had `GoalOutput`, `ConsumedOutput`, and `ImpactKind.DESTRUCTIVE` sitting in the JAR for weeks. The types were there. The parser handled `#@outputs(...)` and `consumes={name:DESTRUCTIVE}` in the annotation syntax. `GoalEdge.causesCascade()` was implemented. But nothing in the codebase used any of it.

Today I wrote the first tests that exercise this cascade mechanism — and in doing so, found the three distinct rollback stories the tutorial track needs to tell.

## The credential change: cascade through consumed outputs

The simplest case. A credential provider declares an output; a downstream API registration consumes it with `DESTRUCTIVE` impact. When the credential changes, the consumer is invalidated, rolled back, and re-provisioned.

![Structural cascade — credential change invalidates consumer](images/structural-cascade.svg)

Two goal files, one edge, one assertion that makes the cascade real:

```java
GoalEdge edge = graph.consumersOf("credential-provider").getFirst();
assertThat(edge.causesCascade()).isTrue();
assertThat(edge.consumes().getFirst().impact())
        .isEqualTo(ImpactKind.DESTRUCTIVE);
```

What matters here isn't the test itself — it's the annotation syntax that makes the cascade declarative. `#@requires(credential-provider, consumes={api-credential:DESTRUCTIVE})` on a goal file is a statement of structural truth: if that output changes, I need to be torn down and rebuilt. No external configuration. No separate dependency map. The goal file carries its own invalidation contract.

## The compliance switch: surgical precision

A US company acquires a European subsidiary. SOC2 controls are running. GDPR needs to activate. The question the topology answers: which goals change?

The compliance module already had the right structure — `#@condition(${framework.soc2})` on access-policy and audit-logging, `#@condition(${framework.gdpr})` on data-classification and consent-tracking, and monitoring-agent unconditional. I didn't need to write new goal files. The test builds registries for different framework configurations and verifies what changes across transitions.

The key assertion: monitoring-agent never appears in any removed set. Across three transitions — SOC2→SOC2+GDPR, SOC2+GDPR→GDPR-only, All→None — the unconditional infrastructure stays. That's surgical invalidation. Terraform would destroy and recreate the entire stack. CaseHub knows which goals are framework-conditional and which are structural.

The more subtle assertion: audit-logging's rollback has exactly one step — `deactivate-pipeline`. No data deletion. Retention at 365 days survives rollback. That's not an accident; it's a regulatory requirement. The rollback is deliberately asymmetric because compliance rules say you can stop collecting, but you cannot reduce what you've already collected.

## The graceful migration: rollback ≠ undo

A database migrates from self-hosted to managed. The achieve path is one step: `terraform-apply`. The rollback path is three: `drain-connections` → `export-data` → `terraform-destroy`.

![Rollback asymmetry — cleanup has steps that creation never needed](images/rollback-asymmetry.svg)

The `export-data` step has no counterpart in the achieve path. It exists only in the rollback, because cleanup requires preserving state that creation never had to think about. This is the strongest argument against Terraform's implicit destroy-is-reverse-of-apply model. Destroy is not apply backwards. Cleanup is a different operation with different requirements, different ordering, and different data preservation guarantees.

The structural cascade carries into this test too. The API service consumes `db-connection` with `DESTRUCTIVE` impact. When the database provider changes, the service is invalidated — same mechanism as the credential change, different domain.

## Three stories, one mechanism

Each test exercises the cascade from a different angle:

| Level | Teaches | New mechanism |
|-------|---------|---------------|
| 22 — Credential change | Output change → consumer invalidation | `#@outputs` + `consumes={:DESTRUCTIVE}` |
| 23 — Compliance switch | Framework change → selective goal activation/deactivation | Conditional goals + surgical precision |
| 24 — Graceful migration | Achieve ≠ rollback; cleanup has its own lifecycle | Asymmetric rollback with data preservation |

All three are dimension tests — `CredentialChangeDimension`, `ComplianceFrameworkSwitchDimension`, `GracefulMigrationDimension` — following the same pattern as the existing topology levels. Parse goals, build a graph, verify the structure, test the planner's cascade behaviour through satisfaction predicates.

The consumed output mechanism is the foundation the rest of the rollback tutorial track builds on. The next issue (#266) shifts from "does the cascade propagate correctly?" to "what happens when a rollback step fails?" — failure resilience rather than happy-path verification. That's a different kind of test entirely.
