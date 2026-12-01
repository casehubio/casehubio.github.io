---
layout: post
title: "Transcript provenance: backlinks from memory to source"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [memory, provenance, mindmap, consolidation, three-layer-architecture]
---

The three-layer memory architecture (#737) stores full transcripts as the
leaf layer, derives experience memories from them, then graduates those
memories into cognitive MindMap nodes. Each layer is more compressed and
abstract than the one below. The problem: nothing pointed backwards. A
graduated node like "Bob looks worried" carried the memory ID it came
from, but that memory carried no reference to the transcript tick that
produced it.

This matters because the whole point of keeping the leaf layer is
reconstructive recall — the ability to walk back from a compressed belief
to the exact words that formed it. Without the backlinks, the transcript
archive is a dead store. You'd have to scan every entry to find the one
that produced a given memory.

## The coordinate scheme

The transcript corpus uses `CorpusStore` with ZIP entries at paths like
`ticks/agent-1/tick-42.json`. The natural coordinate is the entry path
itself — it maps directly to `CorpusReader.read(path)`, so the
reference is also the read key. For consolidated memories that span
multiple ticks, a range captures the first and last transcript path.

The existing `NodeRef(scheme, id, qualifier)` mechanism on MindMap nodes
already handles this pattern. `SubThoughtRef` uses it with scheme
`"sub-thought"` to link nodes back to memories. `OverlayRef` uses
scheme `"overlay"` for perspectival nodes. `TranscriptRef` follows the
same convention:

```java
TranscriptRef.of("ticks/agent-1/tick-42.json")
// → NodeRef("transcript", "ticks/agent-1/tick-42.json", null)

TranscriptRef.ofRange("ticks/agent-1/tick-42.json",
                       "ticks/agent-1/tick-78.json")
// → NodeRef("transcript", "ticks/agent-1/tick-42.json",
//           "ticks/agent-1/tick-78.json")
```

On the memory side, two new attribute keys — `transcript-ref` and
`transcript-ref-end` — carry the same information as flat strings.
The experience recorder in agency passes the ZIP entry path as event
metadata, and the existing `ExperienceEvents.toMemoryInput()` metadata
merge handles it without any neocortex-side code change.

![Provenance chain from transcript to graduated node](images/2026-12-01-transcript-provenance-chain.svg)

## Propagation through consolidation

The interesting part is making sure the reference survives graduation.
When `ExperienceConsolidationPhase` graduates a cluster of memories into
a cognitive node, it now reads `transcript-ref` from each source memory,
sorts by timestamp, and creates a `TranscriptRef.ofRange()` spanning the
earliest to the latest. If only one source has a ref, it becomes a point
reference. If none do — backward compatibility with memories recorded
before this feature — no ref is added.

`SubThoughtConsolidationPhase` does the same, picking the first source
memory's transcript ref. `ConversationBridge` accepts an optional
transcript path and attaches it directly to the nodes it creates, with
a 5-arg backward-compatible overload so external callers don't break.

The full chain is now: transcript ZIP entry → experience memory
(attribute) → graduated node (NodeRef). Every hop is a direct lookup —
no scanning, no indirection through intermediate stores.

## What this doesn't do yet

The backlinks enable three things, but only the links themselves are in
place. Reverse lookup (finding all nodes derived from a specific
transcript entry) would need a MindMapQuery extension or a separate
index. Reconstructive recall — actually walking the chain to rebuild
context — is Phase 4 work alongside condensation chain edges. And
selective re-derivation, re-processing memories when compaction
parameters change, requires the reverse lookup to identify what to
re-process.

The links are the enabler for all three. The implementations are
separate work items, each building on the coordinate scheme that now
exists at every layer.
