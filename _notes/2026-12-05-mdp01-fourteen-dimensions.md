---
layout: post
title: "Fourteen Dimensions"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [extraction-pipeline, biography, cognitive-model, methodology]
---

# Fourteen Dimensions

The methodology audit (#1282) prescribed 35 enrichment dimensions across the extraction pipeline. When I checked actual coverage, 14 of them had zero extraction scripts. The methodology said what to extract. Nothing produced the data.

This is the gap that blocks the full pipeline re-run (#529). Every dimension needs an extraction prompt that feeds the LLM, and the ones that land as entity properties also need a Java handler to import the YAML output into the MindMap store. Until every dimension has both sides wired, running the pipeline produces an incomplete corpus.

## The four-touch-point pattern

The extraction pipeline has two sides. The Python scripts produce the data — one LLM call per memory or entity, structured JSON response, crash-safe atomic writes. The Java handlers import it — entry records deserialized from YAML, CDI-wired handlers that resolve entities and stamp properties onto MindMap nodes.

Adding a new subject-level dimension (moral foundations, defense mechanisms, decision-making, affinity) means touching four files every time:

1. **Entry record** — a Jackson `@JsonIgnoreProperties` record with the dimension's fields
2. **Handler** — `@ApplicationScoped implements BiographyHandler`, resolves the entity, checks idempotency, writes properties via `NodeUpdate.empty().withPropertiesToSet()`
3. **BiographyTemplateTypes** — constant and layer assignment
4. **BiographyProfile + BiographyLoader** — field, compact constructor null-coalescing, switch case, File record, ID validation

This is mechanical. The pattern is identical for all four subject-level handlers. What makes it non-trivial is the backward-compatible constructor chain — BiographyProfile is a Java record with 21 fields, and the existing 16-arg and 17-arg constructors must continue to compile for the 21 call sites in the test suite.

## The phase structure

The 14 dimensions split cleanly by extraction phase:

![Extraction pipeline coverage after #1289](images/2026-12-05-extraction-pipeline-coverage.svg)

**Phase 2a (passage-level)** — four new checklist items added to `enrich_cognitive.py`. Each memory gets annotated with belief extraction, expectation-violation episodes, CAPS training labels, and belief entrenchment tracking. These produce memory attributes, not new YAML types, so no Java handler changes needed.

**Phase 2b (entity-level)** — five new sections added to `enrich_entity.py`. Relationship BDI, theory of mind, per-relationship cognitive state, and motivation taxonomy extend the goals+relationships LLM call. Cognitive schemas extend the reflections+mood call — this was a gap the verification pass caught. The handler existed, the loader was wired, but nothing in the extraction pipeline actually produced the data.

**Phase 1 (structural)** — cultural context extraction added as a dedicated LLM call in `extract_structure.py`. Cultural norms have a distinct structure (norms, context properties, association edges) that doesn't fit the generic entity format.

**Phase 3 (subject-level)** — the new `extract_subject_profile.py` script with four LLM prompts for Haidt moral foundations, Vaillant defense mechanisms, risk/temporal-discounting decision profiles, and domain affinity with reward dimensions. Each produces entity properties imported by its handler.

## What the verification found

I expected the existing scripts to have gaps against the methodology. They didn't — almost. Personality extraction covers all 13 frameworks. Goal taxonomy has all five G7-G11 fields. The one real gap was cognitive schemas: `CognitiveSchemaHandler` and `BiographyLoader` wiring existed, but no extraction prompt anywhere in the pipeline actually asked the LLM to produce schema data. Infrastructure without input.

The methodology is now fully covered. Every prescribed dimension has an extraction prompt, a validation step, coverage tracking in `assemble_corpus.py`, and (where needed) a Java import handler. The pipeline re-run can proceed.
