---
layout: post
title: "Hardening the Playbook Pipeline"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [security, testing, refactoring, topology-compiler, playbooks]
---

# Hardening the Playbook Pipeline

Three issues from the #202 implementation review, all circling the same code: `PlaybookContentResolver` and the topology compiler's playbook resolution path. Each one small, but together they close a gap that's been open since the playbook system landed.

## The path traversal hole

`PlaybookContentResolver.resolve()` takes a `playbookName` from topology YAML and calls `topologyDir.resolve(playbookName + ".playbook.yaml")`. A name like `../../etc/passwd` escapes the topology directory. Low risk in practice — these are compile-time operations on topology files authored by trusted users — but defence in depth matters, and this was explicitly flagged in review.

The fix is four lines: reject any `playbookName` containing `/` or `\` before the resolve call. The input is a logical identifier, not a path. Separators are never valid. I considered the normalize-and-check-containment pattern (`Path.normalize().startsWith()`), but that solves a problem that doesn't exist here — the input shouldn't be a path at all.

## Verifying playbook content transport

`Level16DimensionTest` existed structurally — four containers, `PlaybookApprovalDimension` wired in — but the playbook-specific aspect was never exercised. The test checked that protocols, participants, and policy overrides reached the provisioned channel, but not that the playbook YAML content survived transport. That was gated on qhorus#528, which has since landed.

The qhorus playbook bridge exposes protocol definitions at `GET /api/channels/{channelId}/protocol-definitions/{protocolName}`, returning the stored `yamlContent`. We extended `PlaybookApprovalDimension` to override `execute()`, call super for the existing checks, then hit the protocol-definitions endpoint to verify the content arrived. The assertion checks for `"dispatch-events"` — the same content marker the compilation tests use.

This can't be run locally without a Claudony instance, but it follows the exact HTTP pattern that `GovernedChannelDimension` already uses for its checks.

## Deduplicating the resolution loop

`TopologyCompilerService.resolvePlaybookContents()` and `TopologyTestBase.compileAndResolvePlaybooks()` contained the same fifteen-line loop: iterate nodes, pattern-match `ChannelNodeSpec`, resolve playbook content, enrich the spec, rebuild the `DesiredNode`. If the production path ever changes — adding variable resolution before embedding, for instance — the test helper wouldn't track.

We extracted the loop into `PlaybookContentResolver.resolveAndEnrich()` as a static method. Both callers now delegate to it. The path traversal guard from #244 lives inside `resolve()`, which `resolveAndEnrich` calls internally, so the chain is correct without any additional wiring.

![Playbook resolution before and after](images/playbook-resolution-before-after.svg)

The net effect: +50 lines for the new method and its test, -29 lines of duplication removed from the callers.

## What this opens up

The three changes together mean the playbook resolution path now has a single implementation, input validation, and end-to-end verification from compilation through to live provisioning. When the production path gets extended — variable resolution before embedding is the next likely step — there's one place to change and a live test to catch regressions.
