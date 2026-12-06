---
layout: post
title: "Declare the Goal, Not the Graph"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [desiredstate, goal-system, terraform, ansible, architecture]
series: issue-252-goal-system-alignment
---

# Declare the Goal, Not the Graph

I've been looking at the goal system that's evolved in desiredstate over the past few months — annotations, backward chaining, GOAP+ A* planning, capability-based resolution — and asking what it would mean if ops actually used it. Not in tests, not as a parallel curiosity. As the production compilation path.

The answer is: it replaces every GoalCompiler we have.

## What we were doing

Every ops domain has a GoalCompiler. Deployment, compliance, container, infra — all five follow the identical pattern. Iterate entries. Build `DesiredNode` and `Dependency` lists by hand. Return `CompilationResult.single(factory.of(nodes, deps))`. The graph is procedural. The compiler knows the shape of every dependency, hardcodes `HumanGating.NONE` everywhere, and can't express "I need persistence but I don't care how."

Infra had YAML goal files with `#@` annotations sitting in its resources directory. They proved backward chaining worked, forEach expansion worked, drift detection worked. But InfraGoalCompiler still ran in production. Two parallel systems, disconnected.

## What changes

We're replacing all five GoalCompilers with YAML goal definitions. Full port — no adapters, no wrappers, no remnants. The compilation path becomes: `GoalDiscovery` scans the classpath → `GoalResolver` plans the graph (backward chaining or GOAP+ A*, auto-selected) → `GoalGraphCompiler` converts resolved goals into the DesiredNode/Dependency graph the reconciliation loop already knows.

The runtime SPI stays. `ActualStateAdapter`, `NodeProvisioner`, `FaultPolicy` — these execute what the planner decides. They don't plan.

## What it can express that Terraform and Ansible can't

This is where it gets interesting. Five capabilities that procedural GoalCompilers couldn't express, each paired with a real ops domain:

**Capability-based resolution.** A deployment topology declares `#@requires(service:persistence)`. It doesn't name PostgreSQL. The planner resolves which concrete goal satisfies the capability from what's registered. Terraform can't do this — `module.postgres` is an explicit reference. You can't say "I need persistence" and let the platform decide.

**A* cost optimization.** A container deployment has three paths: local Podman at cost 2, cloud Docker at cost 5, managed K8s at cost 10. Each path has different preconditions. GOAP+ evaluates the world state and picks the cheapest viable path. Ansible runs the playbook you wrote — it doesn't evaluate alternative execution paths.

**Human gating as annotation.** A compliance control gets `#@approval-required`. That single annotation sets `HumanGating.PROVISION_ONLY`, generating a WorkItem for CISO sign-off while ungated goals auto-provision. Terraform gates the entire `terraform apply`, not individual resources.

**Goal-driven drift reconciliation.** When a probe fails on one agent in a fleet of three, the planner replans only the unsatisfied subgraph. One goal in remediation, not three. `terraform plan` replans the entire state file.

**Conditional goals.** `#@condition(${framework.soc2})` activates SOC2-specific goals. Same YAML, different subgraph per framework. Terraform does this with `count = var.is_production ? 1 : 0` on individual resources — you can't conditionally activate coherent subgraphs.

## What the YAML looks like

Here's a compliance goal with human gating and conditional activation:

```yaml
#@goal(access-policy)
#@requires(monitoring-agent)
#@provides(compliance:access-control)
#@approval-required
#@condition(${framework.soc2})

satisfied-when:
  - policy-state:
      name: access-control
      expected: ENFORCED

achieve:
  - provision:
      type: access-policy
      spec:
        name: access-control
        framework: ${framework.name}
```

And a container goal with cost annotation:

```yaml
#@goal(database-container)
#@requires(container-network, volume)
#@provides(service:persistence)
#@cost(2)

satisfied-when:
  - health-check:
      url: jdbc:postgresql://${db.host}:5432/${db.name}

achieve:
  - podman-create:
      type: container
      spec:
        name: ${db.name}
        image: postgres:16-alpine
```

Fifteen goal files across three domains, each parseable by the goal system today. The annotations aren't aspirational — `InfraGoalDefinitionTest` already proves backward chaining, forEach expansion, and drift detection work end-to-end.

## What landed

Batch 1 laid the foundation: YAML goals for deployment (8 goals), compliance (6 goals), container (4 goals), all with passing goal definition tests. Batch 2 deleted every procedural GoalCompiler — 1,500 lines of `DesiredNode` construction by hand — and wired `GoalGraphCompiler` as the production CDI bean. All 142 existing topology tests passed on the first run. No graph shape differences. The goal system handles everything the procedural compilers were doing.

Five new topology test levels (17-21) form a GOAL phase — each exercising one of the five capabilities with a meaningful domain scenario. Capability resolution proves a deployment can declare `#@requires(service:persistence)` and get it. Cost optimization validates that the planner sees `#@cost` annotations on alternative paths. Human gating verifies `#@approval-required` sets `PROVISION_ONLY` without cascading through the dependency chain. Drift reconciliation demonstrates minimal replanning when one goal fails its probe. Conditional goals show framework-parameterized subgraphs via `#@condition`.

![Goal System Compilation Path](images/2026-12-05-goal-compilation-path.svg)
