---
layout: post
title: "The Governance Act Catalogue — What Agents Decide, Formalised"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, normative-layer, templates, corpus, NLP]
series: issue-548-governance-act-catalogue
---

# The Governance Act Catalogue — What Agents Decide, Formalised

The speech act taxonomy tells you that a message is a COMMAND, a DONE, a DECLINE. It doesn't tell you what was commanded, what was completed, what was declined. That's the content layer — and until now, it was unstructured prose. The normative ledger could record *that* a governance act happened, but not *what* it was.

The governance act catalogue fills that gap. Eleven templates, each declaring the structured fields that extraction strategies can pull from agent prose:

![Governance act template catalogue](images/governance-act-catalogue.svg)

The templates map directly to the speech act taxonomy. VOTE and APPROVAL sit on DONE/RESPONSE — they're how agents express judgment. ASSIGNMENT and ESCALATION sit on COMMAND — they're how agents direct work. PROPOSAL sits on PROPOSE, REJECTION on DECLINE, DELEGATION on HANDOFF. Each template carries typed fields (required and optional) that define what a match looks like: a vote has a decision, an assignment has a task and assignee, a delegation has a delegate and constraints.

Two templates don't map to any specific speech act: `implicit_commitment` and `implicit_agreement`. These are for NLP_DETECT — the always-on baseline that watches prose for governance acts the agent never formally declared. "I'll handle the migration by Friday" is an implicit commitment. "Agreed, we'll go with option B" is an implicit agreement. No COMMAND was sent, no formal channel act was performed, but a governance act happened. The catalogue gives the extraction layer a vocabulary for capturing it.

## The catalogue is open

The eleven built-ins are the seed, not the ceiling. `GovernanceActCatalogue` supports runtime registration — an LLM can define new governance acts it wants to detect, a channel configuration can add domain-specific templates. Built-ins are protected from deregistration; everything else is fair game.

This matters because governance acts are domain-dependent. A medical review channel needs templates for diagnosis confirmation and treatment approval. A code review channel needs templates for change request and merge approval. The catalogue gives each channel the vocabulary it needs without hard-coding every possible domain into the platform.

## Corpus as the bridge to matching

Each template also has a variation corpus — 15 natural language patterns per template, committed to source as YAML. These follow the platform's `CorpusLoader` format: `${variable}` substitution, variable constraints, namespace grouping. The corpus is the bridge between the semantic catalogue (what can be detected) and the matching infrastructure (how to detect it). When the NLP_DETECT baseline runs against persisted prose, it has 165 patterns across 11 templates to match against.

The patterns deliberately mix formal and informal registers. "I vote to approve the architecture" and "looks good, approve" are both votes. "Escalating to senior review because the risk profile changed" and "this needs to go higher" are both escalations. Real agent prose doesn't follow a single register — the corpus shouldn't either.
