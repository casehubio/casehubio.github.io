---
layout: post
title: "The Data Was Already There"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [engram, provenance, serialization, bioml]
---

# The Data Was Already There

The pipeline audit from #1507 delivered some uncomfortable numbers: zero edge provenance in the Java engram. Not low coverage — zero. The Python pipeline had 100% coverage on `confidence_origin` and `validation_tier`, 89% on `source_passages` for nodes. The Java pipeline had none of it.

The obvious fear is that the data model is wrong — that `MindMapEdge` doesn't carry the fields and the whole thing needs rethinking. We opened `MindMapEdge.java` expecting a gap, and found `confidence()`, `tier()`, `provenance()`, and `properties()` all right there on the interface. The store even assigns default confidence (STATED) and derives `ValidationTier` from edge type definitions. The data existed on every edge. `EngramSerializer.serializeEdges()` just wasn't writing it.

![Provenance chain from BioML through MindMap to Engram JSON](images/provenance-chain.svg)

The serializer fix was mechanical — six lines in `serializeEdges()` to emit `confidence_origin`, `validation_tier`, and `source_passage` from the edge's existing fields. The node side was the same pattern: `source-passages` was already stored as a node property by both `NodeImportPhase` (on import) and now `BiomlCompiler` (on compilation), but `serializeNodes()` wasn't emitting it as the `source_passages` array the format expects.

The more interesting change was upstream. `BiomlCompiler` was creating edges without confidence — `EdgeInput.of(source, target, type)` with no `.withConfidence()`. The store backfilled STATED as a default, which is fine for relationships (explicit authored declarations) but wrong for cognitive edges. A `@belief` block with `confidence: inferred` was producing a `holds-belief` edge tagged STATED, because the compiler wasn't propagating the block's own confidence to the edge. Three call sites, three `.withConfidence()` additions: relationships get explicit STATED, cognitives get `mapConfidence(cognitive.confidence())`, stance poles get STATED with provenance.

The pattern is worth naming: a provenance gap that looks like a missing feature but is actually a serialization omission. The data model was right. The store was right. The round-trip was broken because the serializer was written before the fields existed on the edge interface, and nobody went back to wire them through when the model caught up.
