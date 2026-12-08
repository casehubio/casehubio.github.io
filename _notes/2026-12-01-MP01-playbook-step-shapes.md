---
layout: post
title: "From mcp-call to Domain DSL"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [playbook, step-shapes, mcp, annotations, dsl]
series: issue-559-playbook-step-shapes-mcp-tools
---

# From mcp-call to Domain DSL

Qhorus has 151 MCP tools spread across 9 `@McpDomain` interfaces — channels, messaging, agents, audit, data, governance, compliance, corpus expansion, and mesh. The platform's `McpStepCatalogWiring` already auto-wires every tool into the playbook step catalog. But the generated step shapes are flat: `mcp-call qhorus/channels_createChannel:` with a bag of string params. No declared outputs, no piping, no domain vocabulary. It works, but a playbook built from those steps reads like raw API calls rather than domain logic.

The goal: make playbook YAML read like a domain DSL.

```yaml
- qhorus.create-channel:
    name: ops-coordination
    semantic: APPEND
    protocols: [REQUEST_RESPONSE, TASK_COMPLETION]
  capture: channel

- qhorus.set-enforcement-mode:
    channel: ${channel.id}
    mode: BLOCKING

- qhorus.register-watchdog:
    channel: ${channel.id}
    condition_type: OBLIGATION_FAN_OUT
    threshold_count: 5
```

Three things make this work: a name that reads as a domain action (`qhorus.create-channel` not `qhorus/channels_createChannel`), a `subject` attribute that lets the step accept its primary input inline, and output declarations that enable `capture:` piping between steps.

## The annotation layer

The platform already has `@GeneratePlugin` — a method-level annotation in `casehub-mcp-api` that controls step generation. It's been there for months, unused. All the right attributes exist: `name`, `description`, `subject`, `exclude`, `optionalParams`. The missing piece was someone annotating the actual tools.

Every `@PlatformQuery` and `@PlatformMutation` method now has a `@GeneratePlugin` above it:

```java
@GeneratePlugin(name = "qhorus.create-channel",
                description = "Create a channel with semantic and protocols",
                subject = "name")
@PlatformMutation("Create a new channel...")
public Channel createChannel(ChannelCreateRequest input) { ... }
```

The `subject` attribute tells the step compiler which parameter is the primary input — the one that can be passed as a bare value. `subject = "channelId"` on `pauseChannel` means a playbook can write `qhorus.pause-channel: <uuid>` without a params block.

![MCP to playbook step pipeline](images/mcp-to-playbook-step-pipeline.svg)

## 151 methods, 22 excluded

Not every tool belongs in a playbook. Diagnostic queries like `routingCandidates` or `channelEnforcement` are useful for ad-hoc debugging but would clutter the step catalog. Those get `@GeneratePlugin(exclude = true)` — still accessible via raw MCP, hidden from the playbook surface.

The heuristic: would a playbook author ever use this in a pipeline, or is it only useful for poking at the system interactively? Config-getter tools that only exist as the read side of a set/get pair (`getGovernanceLayers`, `channelPolicyOverrides`) landed in the exclude pile. The write side (`setGovernanceLayers`, `setPolicyOverrides`) stayed — that's where the action is.

ChannelsApi is the largest domain at 62 methods — 50 active steps, 12 excluded. The smallest domains (AgentsApi, MeshApi) have 7 methods each with zero exclusions.

## The naming problem that wasn't

I expected name collisions — 9 domains, 151 methods, all sharing the `qhorus.` prefix. The only collision was AgentsApi's bare `register()` and `deregister()`, which would auto-derive as `qhorus.register` and `qhorus.deregister`. Ambiguous enough to confuse a playbook author wondering "register what?" Those got explicit overrides: `qhorus.register-agent`, `qhorus.deregister-agent`. Everything else was naturally distinct because the method names already carried their domain context — `createChannel`, `meshRegister`, `shareArtefact`.

## What's left

The annotations compile — they're just Java annotations on existing methods. But the platform's `McpStepCatalogWiring` doesn't read `@GeneratePlugin` yet. That enhancement is tracked as casehubio/platform#1033: teach the wiring to pick up the name, subject, and exclusion from the annotation, and reflect return types into output `Parameter` maps. Until that lands, the annotations are inert metadata. Once it does, all 129 active steps light up in the catalog without any further qhorus changes.
