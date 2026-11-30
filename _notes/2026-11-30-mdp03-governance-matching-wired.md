---
layout: post
title: "Wiring the Governance Matching Engine"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, normative-layer, matching, corpus, speech-acts]
series: issue-547-variation-corpus-infra
---

# Wiring the Governance Matching Engine

The catalogue defines governance acts. The corpus has natural language patterns for them. Until today, nothing connected the two to the actual dispatch pipeline. A message like "assigning security-audit to agent-alpha" went through the normative ledger as opaque prose — the ledger knew it was a COMMAND, but not that it was an *assignment* with a task and assignee.

The matching engine closes that gap. Every dispatched message now runs through the governance corpus, and when a pattern matches, the template name, extracted fields, and match score land on the existing `MessageLedgerEntry` columns.

![Governance act matching pipeline](images/governance-matching-pipeline.svg)

## The type filter that matters

The naive approach is to try every template against every message. That's both wasteful and dangerous — "I approve the design" should match the approval template on a DONE or RESPONSE, but not on a QUERY. The eleven governance act templates each declare which speech act types they apply to: assignment is COMMAND, completion_report is DONE, proposal is PROPOSE. Matching against the wrong type produces false positives that corrode trust in the ledger.

The matching service filters candidates by `applicableTypes()` before attempting a match, and post-filters each result to verify the matched template actually applies to the message type. Two of the five namespaces (`governance:review` and `governance:task`) contain templates for multiple types, so namespace-level filtering alone isn't enough — you need template-level verification.

Two templates break the pattern deliberately: `implicit_commitment` and `implicit_agreement` have empty `applicableTypes`, meaning they match against everything. "I'll handle the deployment" is an implicit commitment regardless of what message type carries it.

## The underscore that broke registration

We hit a constraint I hadn't anticipated: `RegexTemplateCompiler.VALID_VAR_NAME` doesn't allow underscores. The `review.corpus.yaml` had `${alternative_suggested}` as a variable, and the moment `InMemoryTemplateRegistry.register()` tried to compile the patterns, every test exploded with `IllegalArgumentException: Invalid variable name`.

The fix was mechanical — rename to `alternativeSuggested` in both the corpus and `BuiltInGovernanceActs.REJECTION` — but the constraint is worth knowing about. Corpus authors need camelCase or hyphens for variable names. I've filed it as a separate issue; the platform's regex probably should allow underscores, but that's a different conversation.

## Observer, not enforcer

The matching observer is a `MessageObserver` with `LOCAL` scope and `REQUIRES_NEW` transaction semantics. It fires post-commit — after `MessageService.dispatch()` has persisted the message and written the initial ledger entry, the observer reads that entry back and enriches it with template match data.

This is an analytical layer, not an enforcement gate. A matched governance act doesn't block or modify dispatch. It enriches the ledger so downstream consumers — compliance reports, obligation tracking, channel summaries — can query structured governance data instead of parsing prose.

Unmatched messages with applicable types get a WARN log. That's the feedback loop: when the matching engine can't recognise a governance act that should be recognisable, the log signals that the corpus needs a new pattern. Over time, the corpus grows and the unmatched rate drops — without requiring an LLM on every dispatch.

## What this opens up

The ledger now carries structured governance evidence. A compliance query can ask "show me all assignments in this channel" and get back template-matched entries with extracted fields — not a text search over prose content. The MCP tools to query these matches are next, followed by the NLP_DETECT baseline that adds LLM fallback for phrasings the corpus doesn't cover yet.

The deterministic path is the foundation. The LLM is the safety net.
