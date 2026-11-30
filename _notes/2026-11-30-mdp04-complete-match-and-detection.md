---
layout: post
title: "Hardening the Matching Engine: Complete-Match Mode and Dispatch-Time Detection"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, normative-layer, matching, detection, implicit-acts]
series: issue-547-variation-corpus-infra
---

# Hardening the Matching Engine: Complete-Match Mode and Dispatch-Time Detection

The governance act matching engine we wired into the dispatch pipeline had a vulnerability: some corpus patterns matched everything. A pattern like `${decision}` — a single variable with no literal text — compiles to a regex that accepts any input as a "vote." An adversarial probe of the review templates found three patterns this broad. When the message type was RESPONSE or DONE (applicable types for the vote template), arbitrary prose matched as a governance act.

The fix has two layers: strip the bad patterns, and prevent new ones from ever being registered.

## PatternDiscriminator: the structural guard

`PatternDiscriminator` is a startup-time filter. When the governance corpus loads, every pattern is checked: after removing all `${variable}` references, does the remaining text contain at least one word of two or more alphabetic characters? If not, the pattern is stripped and a warning is logged.

This catches the three offenders — `${decision}`, `${decision} — ${rationale}`, and `I ${decision} ${subject}` — while leaving patterns like `assigning ${task} to ${assignee}` (which has "assigning" and "to" as anchors) untouched. The filter is cheap enough to run at startup and prevents future corpus additions from reintroducing the same problem.

We replaced the stripped patterns with anchored alternatives: `voting ${decision}`, `I vote ${decision}`, `my vote: ${decision}`. Each has a distinguishing literal word that the regex can lock onto.

## From observer to dispatch-time detection

The matching engine was running as a `MessageObserver` — a post-dispatch listener in its own `REQUIRES_NEW` transaction. It matched the content, then called `updateTemplateMatch()` to write the result back to the ledger entry. Two code paths. Two transactions. A secondary write that happened after the primary ledger recording was already done.

![Before and after: observer vs dispatch-time detection](images/detection-before-after.svg)

We replaced this with `GovernanceActDetector`, a POJO that runs inside `MessageService.dispatch()` between persist and ledger recording. It produces `DispatchAdvisory` instances with the standard evidence keys — `template_namespace`, `template_name`, `template_fields`, `template_score` — that `LedgerWriteService.record()` already knows how to scan. Single code path. Same transaction. The template fields arrive on the ledger entry as part of the primary write, not as a secondary update.

The detector also does something the observer never did: gap detection. When a template match falls in the `governance:implicit` namespace — meaning the prose implies a commitment or agreement that was never formally declared — it checks `CommitmentStore` for open commitments by that sender in that channel. If none exist, it produces an advisory flagging the gap. "I'll handle the deployment by Friday" without a corresponding COMMAND is now visible as an implicit commitment without structural backing.

## NearMiss guidance

A smaller change, but one that closes the feedback loop: when the playbook protocol evaluation detects a NearMiss — content that structurally resembles a governance template without matching — the advisory now carries `suggestedTemplate` and `suggestedFormat` in its evidence map. An agent in BLOCKING enforcement mode that gets rejected now receives enough information to rephrase conformantly, instead of a bare "unrecognised governance act" message.

## What this opens up

The detector runs against persisted prose — the durable record that survived dispatch. This is the NLP_DETECT baseline from the composable extraction architecture: the always-on consistency layer that catches what structured declarations missed. The next layer is per-channel configuration of extraction policies — MCP_STRUCTURED for deterministic agent declarations, NLP_AUDIT for mismatch detection between prose and structure. Each composes on top of what the baseline already provides.
