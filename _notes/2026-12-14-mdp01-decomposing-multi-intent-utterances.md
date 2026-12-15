---
layout: post
title: "Decomposing Multi-Intent Utterances"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [intent-normaliser, nlp, decomposition, design]
series: issue-1140-compositional-utterance
---

# Decomposing Multi-Intent Utterances

The intent normaliser resolves one piece of text to one intent. That works until someone says "turn on the lights and set the thermostat to 22 and lock the front door." Three intents, one sentence. The system has no concept for this — it tries to match the whole string against its registered patterns, fails, and escalates to the LLM.

The fix isn't to register every combination as a variation. "Turn on lights and lock door" and "lock door and turn on lights" and "turn on lights and set thermostat and lock door" — the combinatorial space is unbounded. The system already knows its atomic intents. It needs to recognise that a sentence contains multiple known intents and split accordingly.

## The Ellipsis Problem

The obvious approach — split on "and" — works for the easy cases. "Turn on lights **and** lock the door" produces two self-contained clauses. But "set the living room to 22 **and** the bedroom to 18" splits into "set the living room to 22" (fine) and "the bedroom to 18" (not a valid utterance). The second clause elides the verb and can't be matched independently without reconstruction.

This is where I expected we'd need a dependency parser or some structural NLP. We didn't. The cascade architecture handles it more cheaply.

## A Cascade Within the Cascade

The existing normaliser already follows a mechanical-first, LLM-fallback philosophy — regex patterns handle what they can, structural matching handles the next tier, and the LLM picks up whatever falls through. We applied the same structure to decomposition:

![Decomposition cascade](images/decomposition-cascade.svg)

The syntactic splitter handles the easy cases — self-contained clauses joined by explicit conjunctions. It doesn't need to handle ellipsis or disambiguate "fish and chips" from "turn on lights and lock the door." Validation handles both: if any clause doesn't resolve against a registered intent, the entire split is rejected and the LLM takes over.

The LLM understands clause structure, reconstructs elided verbs, and produces self-contained clauses. It's expensive, but it only fires when the mechanical splitter can't handle the case.

The learning loop closes the gap over time. When an LLM decomposition is confirmed correct, each reconstructed clause — "set the bedroom to 18" — gets registered as a variation for its matched intent. Next time someone says "set the bedroom to 18", it matches mechanically. The syntactic splitter produces the clause, the variation matches, validation passes, and the LLM is never called.

## Known-Plural: A Fifth Epistemic State

The original design kept decomposition as a separate SPI — a `UtteranceDecomposer` that callers opt into. The decision review caught a flaw in this reasoning.

`IntentResolution` is built on epistemic states: Known (Resolved), Known-underdetermined (Ambiguous), Unknown (Unresolved), Unknowable (OutOfScope). A multi-intent utterance is a genuinely new epistemic state: Known-plural. The system identified the intents — there are just more than one of them. This sits at the same abstraction level as the other four permits, not above them.

Making `Composed` a fifth permit on the sealed hierarchy forces every caller to handle it. In a pre-release platform, that's the point — the compiler tells you what you missed, not a runtime surprise. A separate SPI lets callers silently ignore composition, which is exactly what a pre-release platform shouldn't allow.

The `Composed` permit carries a list of `ClauseResolution` entries — each pairing clause text with its own `IntentResolution` — plus a `CompositionMode` (sequential or unordered). Partial matches express naturally: a `Composed` where clause 1 is `Resolved` and clause 3 is `Unresolved`.

## Conservative Execution

One design choice I'm particularly satisfied with: when a composed utterance has clauses with different confidence bands, the evaluator escalates to the most conservative band across all clauses. If "transfer £100" is auto-execute but "pay Expedia" requires confirmation, the whole composition requires confirmation. You don't auto-execute part of a composed action while asking about another part.

The implementation sits as a CDI decorator at priority `APPLICATION + 200` — inside the existing auto-promoter at `APPLICATION + 100`. When the decomposer resolves individual clauses, it calls the base normaliser directly. Per-clause variations are only registered after the composed result is confirmed correct, not prematurely during decomposition.

Execution orchestration — sequential data flow between tools, partial failure semantics, timeouts — is explicitly deferred to a follow-up issue. This design covers resolution and decision, not execution.
