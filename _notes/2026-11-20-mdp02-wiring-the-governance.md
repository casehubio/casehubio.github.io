---
layout: post
title: "Wiring the Governance"
date: 2026-11-20
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [desiredstate, playbooks, governance, channels, topology, compilation, testing]
series: issue-202-playbook-protocol-topology
---

# Wiring the Governance

Continuation of [Governance as a Playbook](2026-11-20-mdp01-governance-as-a-playbook.md) — that entry covered the design. This one covers building it.

## The compilation pipeline

The design called for playbook content to travel inside the topology graph,
embedded at compile time. The precedent was already there: `CaseTypeNodeSpec`
carries a `definitionPayload` field — raw YAML content loaded by the compiler
and frozen into the graph. Channels needed the same treatment.

Two new fields on `ChannelNodeSpec`: `protocolPlaybooks` (a map from protocol
name to playbook filename) and `protocolPlaybookContents` (a map from protocol
name to embedded YAML content, populated by the compiler). The first is what
the topology author writes. The second is what the runtime receives.

```java
public record ChannelNodeSpec(
        // ... existing fields ...
        List<String> protocols,
        Map<String, String> protocolPlaybooks,
        Map<String, String> protocolPlaybookContents,
        List<String> protocolParticipants,
        Map<String, String> policyOverrides
) implements DeploymentNodeSpec {
```

The validation rule: every key in `protocolPlaybooks` must exist in `protocols`.
You can have protocols without playbooks (built-in protocols like NEGOTIATION)
and protocols with playbooks, on the same channel. The compiler catches mismatches
at compile time — not at deploy time when the topology is already half-provisioned.

![Playbook compilation pipeline — from YAML to embedded content](images/playbook-compilation-pipeline.svg)

## PlaybookContentResolver

A new class that does the actual work: reads `<name>.playbook.yaml` from the
topology directory, validates it through the platform's `PlaybookParser` and
`PlaybookCompiler`, and returns the raw content keyed by protocol name.

The validation is the interesting part. The resolver doesn't just check that
the file exists — it parses the playbook front matter (`playbook: "1.0"`,
`schema: protocol`) and runs a full compilation pass. If a playbook step
references a step type the compiler doesn't know, the topology compilation
fails with a clear error. This catches authoring mistakes early: a typo in
a step name or a malformed match clause surfaces at `mvn test`, not at
runtime when the protocol evaluator hits it.

## Positive file selection

The topology compiler previously used exclusion filters: skip files starting
with `topology-metadata`, skip files named `playbook.yaml`, skip files
ending with `.playbook.yaml`. Every new colocated file type would need
another filter.

We replaced this with a single positive rule: parse each YAML file and
include only those whose root map contains `desiredState:`. The file
declares what it is. Metadata files, playbook files, READMEs — all
excluded because they don't have a `desiredState` root. One rule instead
of a growing exclusion list.

This also cleaned up the Level 01 `playbook.yaml` naming. The old
exact-match exclusion was there because that file predated the
`*.playbook.yaml` convention. With positive selection, it no longer
matters what the file is named — only what it contains.

## Level 16: the tutorial

Level 15 taught built-in protocol declaration — `protocols: [NEGOTIATION]`
with policy overrides. Level 16 teaches the next step: define the protocol
as a playbook.

The topology has a coordinator, three reviewers, and an `approval-gate`
channel binding `QUORUM_APPROVAL` to a colocated `approval-quorum.playbook.yaml`.
The playbook is intentionally minimal — it matches incoming messages by type
(approval or rejection) and emits advisories. The quorum counting and
deadline enforcement live in the platform's evaluator, which is still a
stub. The playbook defines the governance pattern; the evaluator executes
it.

Six compilation tests verify: node count, universal image usage, protocol
playbook reference, embedded content after resolution, channel dependencies,
and policy overrides. The `compileAndResolvePlaybooks` test helper mirrors
the production pipeline — compile the YAML, then resolve playbook content
from the colocated file.

## The dimension test gap

A review finding worth noting: `ChannelsDimension` creates its own test
channel — it never touches the topology-declared `design-review` channel.
Level 15's dimension test passed, but it wasn't actually verifying that
the governed channel was provisioned with its protocol configuration.

`GovernedChannelDimension` fills that gap. It lists channels from the
deployed service, finds the topology-declared one, and verifies protocol,
participants, and policy overrides are all present. The no-arg constructor
defaults to Level 15's `design-review` / `NEGOTIATION` configuration; the
parameterized constructor supports Level 16 and future governed levels.

## What's deferred

Transport and drift detection — `ChannelProvisionHandler` sending
`protocolPlaybookContents` to qhorus, and `ChannelDriftChecker` detecting
when playbook content changes — are gated on qhorus#528 (the
playbook-executor bridge). The compilation surface is complete; the
runtime bridge isn't built yet. Ops ships the consumer surface first.

Path traversal hardening in `PlaybookContentResolver` is filed — the
`playbookName` field comes from topology YAML and currently resolves
without checking for path separators. Low risk since these are
compile-time operations on trusted files, but defence in depth matters.

## Four issues, one stack

The session shipped four issues as stacked branches: #202 (the main
playbook protocol work), #242 (missing INDEX.md entries and READMEs),
#243 (positive file selection refactor), #241 (dimension test gap fix).
Each builds on the last. The stack lands as one sequence.
