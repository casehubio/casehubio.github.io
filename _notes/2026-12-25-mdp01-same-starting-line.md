---
layout: post
title: "Same Starting Line"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [extraction, terminology, prompt-engineering]
---

# Same Starting Line

The biographical pipeline has five stages. For months, two of them shared a name.

Authoring — where the LLM writes biography prose from an entity inventory — and Extraction — where a different LLM pass turns that prose into structured graph data — were both called "generation." The ambiguity bit us during the Darwin re-extraction work. We built an inventory to improve Authoring, then tested it by running Extraction. When the numbers didn't move, the conclusion was that the inventory didn't help. The real conclusion was that we'd tested the wrong stage entirely.

The fix was to name the five stages and ban the word that caused the confusion:

| Stage | What happens |
|-------|-------------|
| **Inventory** | Catalog entities from source material |
| **Authoring** | Write biography prose guided by the inventory |
| **Extraction** | Produce structured data from passages |
| **Gestation** | Consolidation phases enrich and repair |
| **Assembly** | Serialize, validate, deduplicate |

"Generation" is now banned as a stage name. The class names (`GenerationPipeline`, `BiomlGenerator`) stay — renaming is a separate decision — but their Javadoc now says which stage each performs. Every doc names its stage in the opening paragraph.

## The edge gap that wasn't there

The second item was more interesting. Java's extraction was producing 2.6x fewer edges than the equivalent Python pipeline — 350 vs 925 from the same 26 passages. The issue described a missing feature: add a dedicated edge extraction step after entity extraction.

The feature already existed. `MindMapExtractor` had an `EDGE_PROMPT`, a `parseEdges` method, and `GenerationPipeline` called it. None of it worked because eight references to a renamed field — `agentProviderInstance`, now `chatModelInstance` — prevented the class from compiling. The dedicated edge extraction was dead code. Every edge Java produced came from the combined `STRUCTURE_PROMPT` alone.

![Edge extraction before and after](images/edge-extraction-before-after.svg)

Fixing the compilation was the easy part. The harder question was why the prompt produced fewer edges even when it did work. Comparing Java's `EDGE_PROMPT` against Python's `EDGE_SYSTEM` showed three differences:

**Entity context.** Python passed entities with their types — `Darwin (person)`, `HMS Beagle (project)`. Java passed bare names. The LLM couldn't distinguish a person from a place from a concept, which limited the relationships it could infer.

**Volume pressure.** Python's prompt said "a typical passage with 5 entities should produce 4-8 edges" and required a `standalone` justification for any entity with no connections. Java's prompt said "find ALL relationships" — a weaker instruction that lets the model stop early.

**Entity dilution.** `GenerationPipeline` accumulated every entity name across all passages and passed the full list to `parseEdges`. By passage 20, the LLM was seeing hundreds of names from earlier passages, most irrelevant to the current text. Python passed only the current passage's entities and handled cross-passage inference separately.

Three changes: fix the compilation, align the prompt, focus the entity list. The 2.6x gap was the compound effect of a feature that couldn't run, a prompt that didn't push hard enough, and context that grew noisier with every passage.

The pattern is worth remembering. A feature that exists in the code and exists in the tests but doesn't compile is worse than a feature that doesn't exist at all. The absent feature gets noticed. The broken one has a name, a method, a call site — everything that says "this is handled" — except the part where it runs.
