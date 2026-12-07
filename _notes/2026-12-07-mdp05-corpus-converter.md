---
layout: post
title: "Seven Bugs Between the LLM and the Store"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [corpus, biography, import, converter, pipeline]
---

# Seven Bugs Between the LLM and the Store

The biographical extraction pipeline produces an `engram.json` per subject — a consolidated graph of nodes, edges, memories, and enrichments. The Java import pipeline expects typed YAML files. Between them sits `convert_corpus.py`, a ~500-line Python script that maps one format to the other.

I ran it against the post-AAJ Frida engram. It crashed immediately.

The root cause was the same pattern that bit the extraction scripts last session: LLM returns explicit `null` for fields, and Python's `dict.get("key", {})` returns `None` when the key exists with value `None`. The default only fires when the key is absent. We'd fixed this in three extraction scripts already. The converter had the same bug twice.

That was the first of seven.

## The LLM Format Problem

The converter passes LLM-generated enrichment fields through to YAML mostly verbatim — OCC emotions, SEC appraisals, CAPS inputs, action tendencies. The Java records on the other side expect specific types: `Map<String, Double>` for CAPS activations, `List<ActionTendency>` for action tendencies, `Double` for confidence. The LLM doesn't know about the Java types. It returns whatever structure felt right.

Three patterns kept appearing:

**Nested maps where flat maps were expected.** The CAPS topology uses flat node names like `agency_denied` and `physical_threat`. But for some entities, the LLM categorised activations into groups: `{threat: {agency_denied: 0.8}, autonomy: {controlled: 0.7}}`. Jackson sees a nested object where it expects a Double and fails. The fix flattens one level, keeping the leaf values and discarding the category wrappers.

**Structured objects where lists were expected.** Action tendencies are `List<{type, intensity}>` in Java. For most memories, the LLM returned exactly that. For one memory about Diego's emotional contradictions, it returned `{dominant: {type: antagonism, intensity: 0.65}, secondary: [{type: avoidance, intensity: 0.5}]}`. Same data, different shape. The normaliser extracts typed entries from both formats.

**Text notes embedded in numeric maps.** A `caps_input_note` explaining the activation rationale appeared alongside the numeric values. `Map<String, Double>` can't hold a string. The fix strips non-numeric values during flattening.

The remaining bugs: confidence stored as a bare float instead of `{origin, value}` (Marcus Aurelius corpus), PyYAML creating anchor/alias references that Jackson's YAML parser doesn't resolve, and an entity enrichment with a blank attractor name that `NodeInput.of()` rejects.

![Corpus import pipeline and bug locations](images/2026-12-07-corpus-pipeline.svg)

## All Six Subjects

Once the converter was solid, I ran it across all six biographical corpora. Each subject hit a different subset of the bugs — Marcus Aurelius had the confidence-as-float problem, Napoleon had American-spelled `organization`, Atticus Finch had three unmapped subgraph types. The converter accumulated fixes from each subject until all six converted cleanly.

| Subject | Nodes | Edges | Memories |
|---------|-------|-------|----------|
| Frida Kahlo | 215 | 522 | 392 |
| Darwin | 234 | 616 | 438 |
| Napoleon | 269 | 569 | 425 |
| Marcus Aurelius | 238 | 624 | 806 |
| Atticus Finch | 325 | 774 | 985 |
| Hermione Granger | 188 | 455 | 337 |

Marcus Aurelius produces the most memories (806) despite having a medium-sized graph — philosophical content triggers more reflection and mood memories than episodic biography. Atticus Finch is the largest overall: rich interpersonal scenes generate more nodes and experience memories than any other subject.

The `FridaCorpusImportTest` loads the full converted YAML, imports through all 18 biography handlers, and verifies node counts, memory counts, enrichment presence, CAPS weight seeding, and personality profile storage. Eight tests, all green.

## What This Means for the Pipeline

The converter is now the hardened bridge between LLM output and Java import. The seven bugs it hit are a catalogue of LLM output format drift — the extraction prompts say one thing, the LLM returns something close but structurally different. Each bug was a silent format mismatch that only surfaced when the Java deserialiser rejected the data.

The fix pattern was consistent: normalise at the boundary. Don't trust the LLM to match a schema exactly. Accept structural variants, flatten what can be flattened, strip what doesn't belong, and reject what's genuinely wrong (blank names, non-numeric values in numeric maps). The converter now does this for every enrichment field.

The unmapped subgraph types (`artwork`, `historical_event`, `event`, `practice`, `condition`) are worth watching. Each LLM run invents a few new type names for concepts that don't map cleanly to the existing taxonomy. The converter maps the obvious ones (`artwork` → `project`, `event` → `activity`) and warns about the rest. Marcus Aurelius alone produced 15 warnings for Stoic-specific types. A type normalisation table that grows with the corpus would be more sustainable than adding mappings to the converter one at a time.
