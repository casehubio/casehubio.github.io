---
layout: post
title: "Closing the Governance Feedback Loop"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, corpus, pattern-matching, design]
series: issue-557-corpus-expansion-tooling
---

# Closing the Governance Feedback Loop

The governance corpus in qhorus has a problem that every pattern-matching system eventually hits: unmatched input disappears into the void. The corpus recognises 11 governance act templates across 5 namespaces — assignment, delegation, escalation, approval, and so on — but messages that *should* match a template and don't get logged at WARN and forgotten. The signal exists; nothing acts on it.

The design for corpus expansion tooling addresses this by turning that signal into a structured pipeline: discover what's falling through the cracks, generate candidate patterns, validate them against the existing corpus, and approve them into the live registry — all without a restart.

## The sentinel marker trick

The first design challenge was discovery. The normative ledger records `template_namespace` and `template_name` for every dispatched message, so the obvious approach is to query for null entries. The problem: null means "no match was recorded," which covers EVENTs (where detection never runs), blank content (where the guard clause skips), disabled matching, *and* genuinely unmatched messages. A null-inference query drowns in false positives.

The fix is to make `GovernanceActDetector` write a sentinel advisory for the `Unmatched` case — `template_namespace = "governance:unmatched"`. This creates a positive signal that detection ran and found nothing. The query becomes `WHERE template_namespace = 'governance:unmatched'` and returns precisely the messages we care about. The advisory flows through the existing `LedgerWriteService.populateTemplateMatch()` path with zero new infrastructure.

## Approval that changes the live system

The harder design question was what happens when a candidate pattern is approved. The corpus YAML files live on the classpath — they're baked into the jar or native image. You can't write to them at runtime. So the durable store is the database: approved candidates persist in a `CorpusCandidateStore`, and on approval the pattern is hot-loaded into the `InMemoryTemplateRegistry` via `replaceOrRegister()`. On startup, `GovernanceCorpusBootstrap` loads the shipped YAML first, then supplements with approved candidates from the DB. Shipped patterns and runtime-expanded patterns coexist cleanly.

What caught me off-guard was the catalogue registration gap. Hot-loading a pattern into the registry isn't enough — `GovernanceActMatchingService.resolveNamespaces()` queries the `GovernanceActCatalogue` to decide which namespaces to search for a given message type. A new namespace in the registry but not in the catalogue is invisible to the matching pipeline. The approval flow has to register `GovernanceActTemplate` entries in the catalogue alongside the registry mutation.

![Corpus expansion pipeline](images/corpus-expansion-pipeline.svg)

## Differentiated gates, not restricted scope

I initially framed the scope question as a risk tradeoff — should the tooling only add patterns, or also templates and namespaces? The user pushed back: the tooling surfaces options and validates them. The risk isn't in the scope, it's in the approval gate. So all three operations are supported, but the gates are proportional. Adding a pattern to an existing template just needs validation passing. Creating a new template needs validation plus explicit confirmation. Creating a new namespace needs validation, confirmation, and a rationale — because a namespace affects every message type resolution query in the system.

## Deactivation cascades

The design review surfaced an edge case I hadn't considered: deactivating the last pattern of a template, or the last template of a namespace. `TemplateDefinition` and `TemplateNamespace` both throw `IllegalArgumentException` on empty construction. The deactivation flow handles three cases: remove pattern (rebuild namespace), remove last pattern (remove template + deregister catalogue entry), remove last template (deregister namespace entirely). Without this cascade, deactivation crashes on exactly the candidates that need it most — the experimental ones where only DB-sourced patterns exist.

## What this opens up

The pipeline is designed as fine-grained MCP tools specifically so playbooks can automate it. An operator channel with a playbook protocol could run the full cycle — discover, generate, validate, stage, approve — without human intervention. The approval gate differentiates by operation type, so a playbook can auto-approve pattern additions while requiring human review for namespace creation. The LLM-backed `VariationSeeder` (in an optional `corpus-llm/` module) completes the generation step, but the pipeline works without it — patterns can be authored manually and staged through the same validation and approval flow.
