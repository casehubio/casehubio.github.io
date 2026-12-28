---
layout: post
title: "What the Graph Has to Earn"
date: 2026-12-28
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognitive-tck, extraction-bet, orchestrator, evidence, generation-pipeline]
---

# What the Graph Has to Earn

The biographical pipeline extracts, structures, and stores. The orchestrator splits generation into layered discovery passes, assembles targeted briefs, and hands each one to a fresh LLM. The cognitive engine computes drive levels, goal priorities, and personality-weighted dispositions. All of this machinery rests on an assumption that hasn't been tested: does the graph — the structured extraction and computed state — produce better character behaviour than just storing the source passages and writing a good brief?

The cognitive TCK already has evidence that cuts both ways. Golden briefs — three hand-written sentences about who, what happened, how the character feels — pass on every model. The engine's own prompt, built from stored drives and goals, passes on the larger models but fails on haiku. The engine says "Affiliation: 1.0" and "longest without contact 2 days." The brief says "the quiet has started to weigh." Both describe the same state. One works on a small model; the other doesn't.

But that comparison is at levels 1 and 2: one want, one person, recent history. A human can easily write three sentences to frame that. The graph's value proposition was never about simple situations.

## Where computation should matter

![Competing wants — where the graph earns its keep](images/competing-wants-flow.svg)

The graph's value should emerge when wants compete. If W is curious about the ledger AND wants company, and the brief has to convey which is stronger, the brief-writer has to already know the answer. They write "what W wants most right now is to talk with someone" — but that presupposes they've computed the priority ordering from the accumulated state. How long since contact? How intense is the curiosity? Which has been building longer?

The engine computes this mechanically. The `CuriosityPromptSection` already says it in words: "Affiliation edges ahead, but curiosity is present" or "Curiosity is the dominant pull right now." The drive ordering comes from the graph — accumulated observations, time-decayed contact records, information gaps scored by the curiosity subsystem. A brief-writer would have to reason through all of this to frame the two pulls correctly.

GB-005 is the first level 3 entry in the cognitive TCK: two competing wants in the same situation, with state determining the winner. Form A has W after two days without real contact, with moderate curiosity about the ledger — affiliation dominates. Form B has W settled after plenty of company, with the ledger nagging for days — curiosity dominates. Same person, same bench, same mara at the other end. The difference is which pull is stronger.

The entry's constructs audit shows something encouraging: at level 2, the engine had no sentence for how the character feels about the need (the P3 gap — "said as a number" rather than words). At level 3, the engine already has a sentence for which want is stronger. The drive ordering is computed and verbalised. If this is enough for a model to act on — if "Affiliation edges ahead, but curiosity is present" produces the right choice — the graph demonstrates computational value that scales. Computing priority orderings across a hundred scenarios is trivial for the engine; writing a hundred hand-tuned briefs is not.

## The generation-level evidence

Alongside the cognitive comparison, three eval test classes now compare the orchestrated generation pipeline against the monolithic BiomlGenerator. The tests are tagged `llm-eval` and require real API calls — they're the evidence gate for whether the orchestrator replaces the monolithic generator in production.

The comparison is structural, not subjective: count felt items, mechanism entries, per-participant psych annotations, and cross-cutting content (goals, beliefs, reflections). The orchestrator should produce measurably richer output because each layer builds on the previous — L0 discovers events, L1 discovers goals and beliefs informed by those events, L2 discovers reflections and relationships informed by both. A monolithic call tries to do all of this at once and each dimension thins out.

A third test isolates the layer dependency itself: the same orchestrator, run once with condensed prior-layer context in the briefs and once without. If stripping the context makes the output thinner, the layered architecture earns its keep at the generation level too.

## What comes next

GB-005's briefed arm needs the clean model route and 80 LLM calls. The emergent arm needs `EnginePrompt` histories for the competing states and the engine seeded from `characters/`. Both are gated — the entry is written and audited, the framework is documented, and the runs wait for their prerequisites.

The answer to the extraction bet is not settled by one entry. But GB-005 is the first test at the complexity level where the graph's computation should matter more than hand-written words. If it doesn't — if a brief that simply states which want is stronger works just as well as the engine computing it — the graph's value is in orchestration and quality control, not in direct behavioural improvement. That's still valuable. But it's a different architectural story.
