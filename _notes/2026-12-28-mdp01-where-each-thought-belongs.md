---
layout: post
title: "Where Each Thought Belongs"
date: 2026-12-28
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [generation-pipeline, bioml, mode-separation, orchestrator, architecture]
series: issue-1442-orchestrator-fresh-llms
---

# Where Each Thought Belongs

The generation pipeline has a problem that looks like a performance issue but is really a design question: when you ask an LLM to simultaneously discover what events happened, what goals were pursued, what beliefs were held, AND generate rich psychological prose for each one — in a single call — the prose comes out thin. The model is in analytical mode and narrative mode at the same time, and analytical wins. The spike we ran earlier proved this: a targeted brief about one specific event, handed to a fresh LLM with no other task, produces richer psychological annotations than the monolithic call produces for that same event buried in a list of twenty.

The question is what to do with that finding.

## The boundary that isn't arbitrary

The obvious move is to split generation into many small calls. But "many small calls" is not an architecture — it is an observation that the monolithic call is wrong. The architecture requires deciding what each call receives, what order they run in, and what each one's brief should contain. And underneath all of that is a prior question: which content types belong in seed generation at all?

BioML has ten content types that carry psychological prose. Events are grounded in specific moments. Goals, beliefs, and fears are internal states — some period-bound, some lifelong. Reflections are meta-observations across multiple events. Relationships are arcs between people. And developmental dimensions — wounds, tensions, drives, muses — are deep patterns that only emerge from seeing the whole life.

The existing BioML spec already answered part of this. D15 says developmental dimensions are discovered by gestation from the compiled connectome graph, not generated in the seed. The spec was right: a wound is a structural pattern — which events cluster around pain, which beliefs trace back to an early loss. The graph reveals this through node co-occurrence and edge structure. An LLM reading prose can produce the obvious ones from parametric knowledge (any model knows about Darwin's religious crisis), but it misses the structural patterns.

What the spec got wrong — or rather, what it couldn't have gotten right before the spike — was D14: no psych at seed time. That constraint existed because the monolithic call couldn't do both structure and richness in one shot. The orchestrator removes that constraint. Each prose call generates one item with full psychological depth because it is not splitting attention across twenty items. So the seed can now produce events with per-participant psych, goals with period-wise evolution, beliefs grounded in specific experiences, relationships with interaction history — everything except the developmental dimensions that need the graph.

## Three layers, one dependency chain

The layered structure fell out of the dependency analysis. L0 generates events — these are grounded in time and place, discoverable from passages and parametric knowledge. L1 generates goals, beliefs, and fears — these need the events from L0 as context. L2 generates reflections and relationships — these need both events and inner states to identify patterns and arcs.

![Three-layer orchestrator architecture](images/2026-12-28-orchestrator-layers.svg)

Each layer has two phases. A discovery call identifies what exists — JSON output, analytical framing, the right mode for enumeration. Then N prose calls generate each discovered item with a targeted brief assembled by code from the discovery skeleton plus inventory data. Mode separation is structural: discovery and prose never share context, never share a system prompt, never share a conversation history. Each prose call is a fresh `ChatRequest` with one system message and one user message.

The briefs are the key design element. For an event prose call, the brief includes: who was involved (from inventory), what their relationship to the subject is (from inventory), what other events involved the same people (from L0 discovery), and relevant source passages (filtered by entity name matching). The LLM receives three plain sentences of context and generates one rich event block. It does not need to discover who was present or what their relationship is — the orchestrator already knows, because the inventory is structured data.

## What the review caught

The orchestrator passed all its tests on the first run. The integration test exercised L0 through L2 with canned mock responses, the concurrency test verified bounded parallelism with virtual threads, the contract test confirmed the merged document validates and parses. Everything green.

Then the code review caught something the tests could not: the discovery prompts instruct the LLM to produce JSON with field names like `relatedEventIds`, but the parser reads `relatedEvents`. Every cross-layer reference — the entire reason the layered architecture exists — was silently empty. The tests passed because the test fixtures used the parser's field names, not what a real LLM would produce. The unit tests for the parser were correct in isolation. The integration test's canned responses matched the parser. The mismatch lived in the gap between the prompt text and the fixture data, and no test bridged that gap.

This is the kind of bug that never appears in a test run and only appears in a real LLM run — the system looks correct from every angle except the one where the components actually talk to each other through an LLM. The fix was one line in the parser (align field names to the prompts). The lesson is that when two components communicate through an LLM, the contract between them is the prompt text, and the test fixtures need to be derived from the prompt, not from the parser.

The review also caught a subtler issue: when a prose call fails after three retries and the item is skipped, the returned list is shorter than the input. The positional mapping from skeletons to fragments — `skeletons[i] → fragments[i]` — silently shifts, putting the wrong psychological prose into the condensation that feeds the next layer. Correct system, wrong data, propagating silently downstream. The fix was to preserve null positions so the index alignment holds even on partial failure.

## Where it sits in the pipeline

The orchestrator replaces one step in the pipeline and leaves everything downstream unchanged. `BiomlCompiler` still reads valid BioML and compiles to a connectome. `SeedRestructurePhase` still runs cross-period event dedup. Gestation still discovers developmental dimensions from the enriched connectome. The import loop still feeds gaps back. The only change is at the generation boundary: one call to `OrchestratedBiomlGenerator.generate()` replaces N calls to `BiomlGenerator.generateBioml()`.

The wiring is intentionally deferred. The orchestrator exists and is tested, but nothing calls it in production yet. The next step is the eval tests — run both generators on the same subject, compare the psychological richness of the output with `PsychStats`, and demonstrate that the layered approach actually produces what the design argues it should. The architecture is a hypothesis until the numbers confirm it.

What made this design work was placing each content type by asking a checkable question: what information does this content need for richness, and where does that information become available? Events need participants and context — available at seed time. Developmental dimensions need graph structure — available after compilation. The boundary is not arbitrary; it is determined by what each processing stage can see.
