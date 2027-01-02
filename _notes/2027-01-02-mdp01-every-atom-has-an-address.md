---
layout: post
title: "Every Atom Has an Address"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [bioml, provenance, compiler, engram, terminology]
---

# Every Atom Has an Address

The BioML compiler flattens a hierarchical document into flat memory attributes, MindMap nodes, and edges. Once compiled, an engram memory has no way to trace back to the BioML block that produced it. That's a problem for three things the pipeline needs to do next: selective re-gestation (invalidate only the atoms that trace to weak source blocks), quality inspection (trace a suspicious memory to its original authored content), and impact analysis (when a BioML block is revised, know exactly which downstream atoms to invalidate).

The fix is a provenance index — a supplement file that records, for every atom the compiler produces, where it came from.

## What's an atom

An atom is any information encoding in the engram: a memory's text, an attribute value, a node property, a node label, an edge. The granularity matters. A single BioML psych block produces multiple atoms on a single memory — `event-type` comes from the block type rule, `period` from the enclosing event's `when`, `related-entities` from `relates`. Each has different provenance. Tracking at the memory level would lose this — you'd know the memory came from an event, but not which attribute came from which field.

![Atom-level provenance maps every engram atom back to its BioML source](images/2027-01-02-atom-provenance.svg)

The address scheme has two parts. The atom side uses the store-assigned ID (memoryId, nodeId, edgeId) plus a field discriminator — `event-type` for an attribute, `kind` for a node property, null for text or edges. The source side uses the BioML block type and block ID plus the field within that block.

## The storeAndRecord pattern

The compiler has seven methods that produce atoms: `compileEntity`, `compileEvent`, `compileCognitive`, `compileTheme`, `compileStancePole`, `storePsychMemories`, and `applyScope`. Each calls `ctx.memory.store(input)` — which returns a memoryId that was previously discarded.

The instrumentation adds a `storeAndRecord` helper on `CompileContext` that captures the memoryId and records provenance for the text, every attribute, and PAD values in one call. The interesting design choice: scope-derived attributes get distinct derivation rules (`applyScope.eventType`, `applyScope.period`) while direct attributes inherit the compile method's rule. This matters because scope attributes flow down the hierarchy — `period` on a psych memory came from the enclosing event's `when`, not from the psych block itself.

```java
String storeAndRecord(MemoryInput input, String blockType,
                      String blockId, String rule) {
    String memoryId = memory.store(input);
    provenance.record(
        new AtomAddress(MEMORY_TEXT, memoryId, null),
        new SourceLocation(blockType, blockId, "text"), rule);
    for (var attr : input.attributes().entrySet()) {
        String attrRule = SCOPE_ATTR_RULES
            .getOrDefault(attr.getKey(), rule);
        provenance.record(
            new AtomAddress(MEMORY_ATTR, memoryId, attr.getKey()),
            new SourceLocation(blockType, blockId, attr.getKey()),
            attrRule);
    }
    // ...
}
```

Each call site becomes a one-liner: `ctx.storeAndRecord(input, "event", event.id(), "compileEvent.observation")`. The block type and block ID give you the BioML source. The derivation rule tells you which compiler path produced it.

## Bidirectional by construction

The index supports both directions: given a memoryId, find all source blocks that contributed; given a block ID, find all atoms it produced. The forward direction (atom → source) is the primary data structure — a flat list of entries. The reverse direction (source → atoms) is built during serialization as a derived index. No separate data structure to keep in sync.

![Bidirectional lookup from the same index](images/2027-01-02-bidirectional-index.svg)

The provenance file sits alongside the engram as `<name>-provenance.json`, loaded only when something needs to trace back. The engram stays lean for LLM consumption — no provenance metadata in the brief.

## The terminology cleanup

A separate piece of work this session: the three-way content taxonomy that the compiler uses to decide what gets temporal scope. The blog entries and spec were using "happenings," "stances," and "themes" as category names — throwaway terms from early design conversations that propagated into specifications without literature grounding.

The audit revealed that the taxonomy is itself novel — it classifies content by *temporal semantics* (how each type relates to time), which cuts across McAdams' personality levels rather than mapping to them. Forcing McAdams' personality-level terms onto a temporal-semantics taxonomy creates a conceptual axis mismatch.

The fix: use BioML's own block-type names — **events**, **cognitives**, **themes** — with literature grounding via citation in the prose. Each maps to its source (Conway for events, McAdams Level 2 for cognitives, McAdams Level 3 for themes) without borrowing a term from a different conceptual axis. A terminology register in the literature review documents every choice, every rejected alternative, and every term borrowed directly from the literature.
