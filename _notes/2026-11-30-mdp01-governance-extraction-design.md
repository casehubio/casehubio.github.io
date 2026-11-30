---
layout: post
title: "Agents Communicate in Prose — The Infrastructure Derives"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, normative-layer, design, NLP, template-matching]
series: issue-551-governance-act-templates
---

# Agents Communicate in Prose — The Infrastructure Derives

I went into this session thinking the question was simple: where should governance act extraction live? Three hours later I'd argued myself into four different positions, dispatched a critique agent to challenge the third one, and landed somewhere none of the positions had started.

The question was genuine. When an agent sends "I approve the architecture because it handles failover," the normative ledger now records structured fields — namespace, template name, extracted fields, confidence score. That's #546, landed. The question is how those fields get populated.

## The approaches we thrashed through

**NLP extraction from prose.** The agent just writes natural language. The system extracts governance acts using template matching. This was the original design — the normative layer thesis is "the LLM reasons; the infrastructure enforces, records, and derives." NLP extraction is the "derives" part.

**MCP structured parameters.** Add `template` and `template_fields` to the `send_message` MCP tool. The agent declares the governance act explicitly alongside its prose. Deterministic, zero inference cost, no misclassification risk.

**NLP as audit layer.** The agent sends structured parameters, NLP also runs and verifies the prose matches the declaration. Claim vs evidence model.

I dispatched a critique agent to stress-test the NLP-primary position. It came back with a point I hadn't considered: MCP calls aren't transactional. They can fail partway through — commitment opened but ledger write incomplete, structured parameters lost but prose persisted. The prose is the durable record. The structured declaration might not survive.

That reframed the entire discussion. NLP extraction against persisted prose isn't an alternative to structured declarations — it's the **consistency layer** that catches what the structured path missed.

## Where we landed: composable per-channel policies

The right answer isn't picking one approach. It's making governance extraction a channel-scoped policy with composable layers:

![Composable governance extraction layers](images/governance-extraction-layers.svg)

The baseline — NLP_DETECT — always runs. It watches persisted prose for governance acts, whether or not they were formally declared. It catches implicit commitments ("agreed, I'll handle the migration by Friday" without a COMMAND), undeclared agreements, and gaps between what the prose says and what the structured state records.

Additional layers compose on top per channel. An agent-to-agent coordination channel adds MCP_STRUCTURED for deterministic declarations. A Slack-backed channel relies on the baseline alone. A compliance review channel adds NLP_AUDIT for mismatch detection.

Different channels, different policies — same pattern as enforcement modes and protocol configuration that already exist. The formality is a property of the forum, not the participants.

## Why NLP_DETECT as the baseline

The strongest argument came from a direction I didn't expect: MCP reliability. Structured MCP calls are fire-and-forget at the transport level. No transactional guarantees, no replay. If the declaration is lost, the prose is what survived — it went through `MessageService.dispatch()`, it's persisted, it's in the ledger content field.

NLP running against the durable prose record is the reconciliation layer. It doesn't compete with structured declarations — it verifies the world is consistent. When an agent's prose implies a commitment but no commitment record exists, the system flags the gap.

The governance act catalogue feeds all modes equally. Three templates to start — vote, approval, assignment — each with typed fields and applicable message types. The catalogue defines what can be captured; the channel policy defines how.
