---
layout: post
title: "Governance as a Playbook"
date: 2026-11-20
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [desiredstate, playbooks, governance, channels, protocols, nlp, multi-agent]
series: issue-202-playbook-protocol-topology
---

# Governance as a Playbook

The question that started this wasn't technical. It was: how should LLM
agents agree on things?

Traditional agent coordination is REST calls feeding into a workflow.
Structured data, defined interfaces, state machines. That works when the
agents are services — input in, output out. But LLMs reason in prose.
They negotiate by writing paragraphs, not by posting JSON to an endpoint.
The machinery that governs their collaboration has to meet them where they
are.

## Channels are the right substrate

CaseHub's channels give agents a shared conversational space with temporal
ordering. Every participant sees what everyone else said. For LLMs, that's
genuinely valuable — they reason well when they can see the full context
of a discussion. A channel is a blackboard with history.

But a channel without governance is just noise. Three LLMs on an open
channel will repeat each other, contradict each other, and never converge.
They need facilitation — the same way a human meeting needs someone to
say "we've heard from everyone, let's vote."

## Playbooks are the facilitation

The platform's playbook system already has the primitives:

- `barrier: { count: 3 }` — wait for N participants
- `timeout: PT4H` — enforce a deadline
- `match: "${event.type}"` with `cases:` — route on what happened
- `advisory:` — observe and report without controlling

These map directly to meeting facilitation. The playbook doesn't speak for
the participants — it tracks the discussion and signals when protocol
conditions are met. Quorum reached. Deadline expired. Escalation needed.

A protocol playbook sits on the channel's message stream as a stateful
event processor. Each dispatched message is an event. The playbook
maintains state across messages and returns advisories describing its
assessment.

![How playbook protocols process agent prose](images/playbook-protocol-flow.svg)

## The prose problem

Here's where it gets interesting. The playbook processes structured events —
`{ type: "vote", decision: "approve" }`. But the agent posts prose: "I
approve this design because the error handling is solid."

Forcing agents to produce JSON loses the value of natural language — other
agents and humans can't read it on the channel. The prose IS the
collaboration. But the protocol needs structure to function.

The solution is template-based extraction. Each protocol playbook declares
templates — sentence patterns with named variables:

```yaml
templates:
  vote:
    keywords: [approve, reject, abstain]
    pattern: "I ${decision} because ${rationale}"
```

The runtime matches incoming messages against these templates using NLP:
keyword matching narrows candidates, structural pattern matching selects
the template, and variable extraction pulls out the values. "I approve
because the error handling is solid" matches the vote template, extracts
`decision=approve` and `rationale="the error handling is solid"`.

Messages that don't match any template pass through as plain conversation.
The protocol ignores them; other agents still see them. The governance is
selective — it processes protocol-significant utterances and lets
everything else flow naturally.

The templates compile down to NLP parse structures, not string patterns.
Stemming handles inflection ("approve"/"approved"/"approving" all match).
POS tagging handles structural variation ("I approve" vs "We approved"
vs "This is approved"). Either the parse matches and the extraction is
guaranteed correct, or it doesn't match and the message is treated as
conversation.

## What the YAML surface looks like

In a topology, you declare a channel with a playbook-backed protocol the
same way you declare any other channel — just with one additional field:

```yaml
approval-gate:
  type: channel
  spec:
    name: approval-gate
    semantic: APPEND
    protocols: [QUORUM_APPROVAL]
    protocolPlaybooks:
      QUORUM_APPROVAL: approval-quorum
    protocolParticipants: [coordinator, reviewer-1, reviewer-2]
    policyOverrides:
      approval.quorum: 3
      approval.deadline: PT4H
```

The `protocolPlaybooks` map binds protocol names to colocated playbook
files. The compiler reads `approval-quorum.playbook.yaml` from the same
directory, validates it with the playbook compiler, and embeds the content
in the topology graph. At runtime, the playbook executor runs it as the
protocol's evaluation logic.

## The dependency chain

This design session surfaced that the runtime bridge — connecting the
playbook executor to channel dispatch — doesn't exist yet. The platform's
`PlaybookProtocolEvaluator` was retired because protocol playbooks should
use the standard executor, but nobody built the bridge between channel
dispatch and the executor.

Five issues filed across three repos:

- **qhorus#528** — the dispatch-to-executor bridge
- **qhorus#529** — timer events for deadline-based protocols
- **qhorus#530** — a latent bug where policy overrides aren't visible at
  channel init time
- **platform#922** — NLP template extraction with keyword matching,
  structural pattern matching, and variable interpolation
- **casehub-ops#240** — Level 17, where governed conversations gain
  institutional memory via neocortex

Ops owns the consumer surface: YAML binding, compile-time validation,
definition transport. The runtime lives in qhorus and platform where it
belongs.

## Where this leads

Level 15 teaches built-in protocols. Level 16 teaches playbook-backed
protocols. Level 17 — when it comes — teaches institutional memory, where
governed conversations build on everything the team has learned before.

The progression tells a story: agents communicate (channels), agents
follow governance patterns (protocols), agents define their own governance
(playbooks), agents learn from their governance (neocortex). Each layer
builds on the last. Each is a topology YAML declaration that the
reconciliation loop makes real.

The practical bet: anyone deploying a CaseHub topology with multiple
agents and channels gets governed collaboration for free. The playbook
protocol is one field on a channel they're already declaring. If the
platform educates, advocates, and makes it easy — this is how multi-agent
governance works.BOM
