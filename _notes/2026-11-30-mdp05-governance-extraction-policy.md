---
title: "Governance extraction becomes a channel choice"
date: 2026-11-30
author: mdp
entry_type: note
subtype: diary
series: issue-554-governance-extraction-policy
projects:
  - casehubio/qhorus
tags: [governance, channel-policy, speech-act, MCP, corpus-match]
---

# Governance extraction becomes a channel choice

The NLP baseline (#553) detects governance acts in every message. That's the right default — prose is the durable record, and the NLP layer catches what structured declarations miss. But not every channel needs the same extraction stack. A compliance review channel wants agents to declare their governance acts explicitly, with score 1.0 and no inference ambiguity. A freeform collaboration channel just needs the baseline watching for implicit commitments.

This work makes governance extraction a per-channel composable policy. Three layers now exist: the always-on NLP_DETECT baseline, MCP_STRUCTURED for explicit declarations, and CORPUS_MATCH for deterministic confidence.

## The policyOverrides decision

The first question was where the channel configuration lives. A dedicated `Channel.governanceLayers` field would be type-safe but means a migration, a new record component, builder changes, config bootstrap wiring — the full ceremony for a field that currently has one possible value. The existing `policyOverrides` mechanism (`Map<String, String>` with merge semantics) handles this with zero migration. The key is `governance-layers`, the value is a CSV of layer names.

A first-class `governanceLayers` property on `ChannelConfig` provides the YAML ergonomics without a database column. The bootstrap maps it to `policyOverrides` internally, merging with any other overrides declared in the same YAML block. Drift detection compares the declared layers against what's actually stored on the channel — covering both the first-class property and the raw policyOverrides path in a single comparison.

## How structured declarations flow

MCP_STRUCTURED declarations come from the tool boundary (`sendMessage` with `template` and `templateFields` params), but the detection logic lives inside `MessageService.dispatch()`. Without changing `MessageDispatch` — which would affect every dispatch path in the system — the structured declaration needs a side-channel.

A `@RequestScoped` holder bean solves this cleanly. The tool boundary builds a `StructuredDeclaration` record, sets it on the holder, calls dispatch, and clears the holder afterward. `MessageService` reads the holder via a supplier (guarded for `ContextNotActiveException` in background contexts), then passes the declaration to `GovernanceActDetector.detect()` alongside the channel's enabled layers.

The detector runs both paths in a single call. NLP_DETECT always runs. MCP_STRUCTURED produces an advisory with score 1.0 when the layer is enabled and a declaration is present. The structured advisory is placed first in the list — it wins for ledger population because `LedgerWriteService.populateTemplateMatch()` takes the first advisory with `template_name` evidence.

![Governance extraction dispatch flow](images/governance-extraction-flow.svg)

## Mismatch detection for free

When both paths fire on the same message, the detector compares template names. If NLP detects `assignment` but the structured declaration says `review_request`, that's a WARNING advisory with source `governance:mismatch`. The baseline acts as the consistency checker against the structured path. The comparison is namespace-aware when the structured declaration specifies a namespace, and name-only when it doesn't.

| NLP result | Structured declaration | Outcome |
|-----------|----------------------|---------|
| `assignment` | `assignment` | Both advisories, no mismatch |
| `assignment` | `review_request` | Both advisories + WARNING mismatch |
| unmatched | `assignment` | Structured advisory only |
| `assignment` | (none) | NLP advisory only (baseline) |

## CORPUS_MATCH — deterministic confidence from the same matching engine

The interesting thing about CORPUS_MATCH is what it doesn't do: it doesn't add a new matching strategy. The existing `GovernanceActMatchingService` already runs deterministic regex/structural matching against the template corpus. There's no LLM inference to shortcut. What CORPUS_MATCH changes is how the system interprets the result.

When a channel enables CORPUS_MATCH, matched results get source `governance:corpus` and score 1.0 instead of `governance:detect` with the natural regex score. Same call, different confidence tag. The ledger entry records the deterministic confidence, and downstream consumers — enforcement, audit, compliance — can distinguish corpus-verified matches from NLP-inferred ones.

This is the tag-upgrade pattern: reinterpret an existing result rather than compute a new one. It works because the matching engine is already deterministic. When NLP_DETECT eventually gets LLM capabilities — matching prose that doesn't fit any corpus pattern — the tag-upgrade branch naturally splits into two separate calls. The advisory contract doesn't change; only the source of truth behind each tag does.

NLP_AUDIT exists as a declared enum value with no behaviour yet. Its role — verifying that structured declarations semantically match the prose content — needs an LLM verification SPI that doesn't exist. The enum value is deployed so channels can declare it ahead of the implementation landing. `fromCsv()` already handles forward-compatible parsing: unknown values are logged and skipped.

## What this opens up

The composable model is now three layers deep. The question that matters is convergence: will channels develop genuinely different extraction stacks, or will most production channels end up with `MCP_STRUCTURED,CORPUS_MATCH` as the default? The policyOverrides approach and the YAML property both handle either outcome. If the stacks diverge — compliance wanting full-stack, ephemeral wanting baseline-only — the per-channel model is already in place.
