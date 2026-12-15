---
layout: post
title: "Corpus Observability and the Reactive Rule Language"
date: 2026-12-15
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, corpus-health, playbook, rules, cep, reactive]
---

# Corpus Observability and the Reactive Rule Language

Two things happened today that look unrelated but converge on the same question: how does the platform know what it knows, and how does it react when that changes?

## Making the corpus visible

The variation corpus has had management and usage tracking since yesterday. Today we added the health layer — a `CorpusHealthReportProvider` that answers six questions operators actually care about:

- **Growth:** how many variations are being added, and when? Computed from `VariationDetail.createdAt` timestamps, grouped by day.
- **Coverage:** what fraction of queries resolve mechanically, without touching the LLM?
- **Gaps:** which intents have too few variations to match reliably?
- **Staleness:** which intents haven't been hit in 30 days — are they dead, or just rare?
- **Promotion velocity:** how fast are LLM resolutions graduating to mechanical patterns?
- **Quality distribution:** what's the mix of manual, confirmed, generated, and transferred variations?

![Corpus health metrics flow](images/2026-12-15-corpus-health-flow.svg)

The design decision that mattered: derive history from timestamps rather than introduce a snapshot store. Every `VariationDetail` already carries `createdAt` and `lastHitAt`. Growth curves, staleness detection, and quality breakdown can all be computed from data that already exists. No new persistence, no scheduled jobs capturing state — the history is implicit in the records.

This works because five of the six metrics are either live ratios (coverage) or derivable from per-variation metadata (growth, gaps, staleness, quality). The one exception — promotion velocity — relies on `IntentMetrics` counters that are point-in-time since JVM startup. Good enough for a health dashboard; not good enough for trend analysis. That's a known trade-off, not an open problem.

The provider sits alongside the existing `VariationUsageReportProvider` and `IntentNormaliserReportProvider` under its own `@McpDomain("corpus-health")` domain. Same SPI, same MCP accessibility, different question being answered.

## The reactive rule language

The more interesting conversation was about playbook `on:` handlers. The original issue (#707) proposed YAML event handlers — a `when:` guard on a single event, firing steps reactively during playbook execution. Standard callback pattern.

The problem: it's rules. `when X happens, do Y` evaluated continuously within a scope is exactly what the rule engine already does — with condition-action reactivity, working memory, and forward chaining. And the moment someone wants "if pressure exceeds threshold AND no redistribution happened in the last five minutes," they've outgrown single-event callbacks and need temporal joins.

The rule engine already handles that via accumulate and sliding windows. That's CEP — complex event processing — without needing a separate event-handler subsystem.

So the direction we landed on: `on:` blocks in playbooks should be a reactive rule language with tiered compilation. The author writes the same surface syntax at every tier. The compiler picks the execution strategy:

| Tier | What the author writes | What it compiles to |
|------|----------------------|-------------------|
| Simple | Single event, no condition | Listener function |
| Guarded | Event + `when:` predicate | Filtered listener |
| Temporal | Multiple events, windows | Drools CEP rules |
| Custom CEP | Patterns Drools doesn't cover yet | Bridge layer |

The key insight: the playbook IS the rule scope. A playbook that declares `on:` blocks is defining a CEP rule set bounded by its lifetime. Rules activate when the playbook starts, retract when it ends. Child playbooks that declare their own `on:` blocks get their own scope — rules nest with the call stack, no explicit activation group management needed.

And the layering is additive. Start with a pure sequential playbook. Add a listener. Need a time window? The compiler upgrades to CEP. Need full forward chaining? The Drools session is available as a step, not forced on every playbook. Each tier adds capability without rewriting what's below.

This reframes three separate issues (#707 event handlers, #687 temporal sequences, #1153 NLP reflex as rule resolver) as facets of the same design. The playbook reactive rule language is the unifying abstraction.
