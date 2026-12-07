---
layout: post
title: "When Agents Learn to Speak"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [vocabulary, speech-acts, capability, routing, searle]
---

# When Agents Learn to Speak

Capabilities tell you what an agent can do. They don't tell you how it communicates. An agent that answers questions and an agent that issues commands both declare `code-review` as a capability — but routing a judgment request to a question-answerer is a waste of everyone's time.

Qhorus already solved this classification problem. Its `MessageType` enum has eleven speech act types grounded in Searle's illocutionary taxonomy, with the theoretical foundation documented in ADR-0005. The types map to Searle's categories: directives (QUERY, COMMAND), assertives (RESPONSE, STATUS, DECLINE), commissives (PROPOSE, JUDGMENT), declaratives (HANDOFF, DONE, FAILURE), and EVENT as a standalone perlocutionary record. Each category carries distinct deontic semantics — directives create obligations, assertives discharge them, declaratives change institutional reality.

The problem: those types lived in qhorus. The vocabulary subsumption machinery that makes eidos's `specializes()` hierarchy useful for routing — where an agent declaring `DIRECTIVE` support automatically matches `QUERY` and `COMMAND` — wasn't available to interaction types.

## What Changed

I moved the taxonomy into `casehub-eidos-vocab` as `InteractionTypeTerm`, a fifteen-constant enum. The four Searle illocutionary categories (DIRECTIVE, ASSERTIVE, COMMISSIVE, DECLARATIVE) are grouping roots. The eleven concrete types specialise their parent category via `specializes()`. EVENT stands alone — it has no illocutionary force and no parent.

![InteractionTypeTerm Searle hierarchy](images/2026-12-07-searle-interaction-hierarchy.svg)

The hierarchy gives routing free subsumption matching. An agent that declares support for `directive` interactions automatically matches queries for `query` or `command` — the same mechanism that already works for capability vocabularies.

A new field on `AgentCapability` — `supportedInteractions` — carries the interaction types a capability handles. It's string-valued and validated against the interaction-type vocabulary at registration time, following the same conditional validation pattern as `capabilityVocabulary`: if the vocabulary is on the classpath, terms are checked; if not, strings pass through unvalidated.

```java
AgentCapability.builder()
    .name("code-review")
    .supportedInteractions(List.of("query", "response", "judgment"))
    .build();
```

The field renders in A2A_CARD (for routing engines) and in MARKDOWN/PROSE (so the agent itself knows what interactions it handles).

## The Review Catch

A fresh-context reviewer caught two bugs I'd missed. First: `supportedInteractions` was in the descriptor hash payload but missing from `assembleA2aCard()` — routing engines would compute the right cache key but never see the field in the actual card. Second: I'd placed the field inside the A2A_CARD-only rendering block but also rendered it in MARKDOWN, which meant changing an agent's supported interactions wouldn't invalidate the MARKDOWN cache. Both are the kind of coherence bug that's invisible when you're inside the implementation but obvious to someone reading the renderer with fresh eyes.

## What This Opens Up

The interaction taxonomy is a vocabulary now, not an enum in a single project. Any CaseHub application can register agents with declared interaction patterns and query them through the registry's subsumption matching. A routing engine can distinguish between an agent that takes commands and one that answers questions — without parsing message content to figure out the difference.

Qhorus's `MessageType` becomes a thin consumer. The normative semantics — deontic effects, commitment operations, defeasibility rules — stay in qhorus where they belong. The classification layer is shared infrastructure.
