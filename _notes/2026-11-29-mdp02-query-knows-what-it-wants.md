---
layout: post
title: "The query knows what it wants"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [mindmap, query, data-integrity, anti-pattern]
---

# The query knows what it wants

MindMapQuery had a blind spot. It could filter by type, subgraph, text,
traits, confidence, temporal bounds — but not by node properties. And
properties are where the cognitive pipeline stores everything that
matters: which agent owns a node, what kind of cognitive artefact it
represents, which drive axis it tracks.

The result was a pattern that had spread across 17 call sites: fetch
all nodes of a type (up to 2000), then filter by property in Java.
The limit applied before the filter. Any tenant with enough nodes of
a given type would silently lose data past the cut.

I found this during the #1064 fix, where the immediate patch was
raising the limit from 200 to 2000. That bought time but didn't fix
the architecture. The nodes that matched a property filter were a
small fraction of the total — sometimes 15 out of 2000. Fetching
1985 nodes to throw them away is waste. Fetching 200 and hoping the
15 you need are in there is a bug.

![Before and after: filter moves from Java to the query](images/property-filter-before-after.svg)

The fix is two predicates on `MindMapQuery`:

**`withPropertyFilter(key, value)`** pushes an exact-match check into
the store. In SQLite, it becomes `json_extract(properties, '$.key') = ?`.
In the in-memory store, it becomes `properties.get(key).equals(value)`.
The limit now applies to the filtered result set — if 15 nodes match,
you get 15 nodes, not a random subset that happened to land before the
cut.

```java
store.search(MindMapQuery.of(tenantId, 2000)
    .withType(SubgraphTypes.COGNITIVE)
    .withPropertyFilter("cognitiveKind", "drive-intensity")
    .withPropertyFilter("agent-id", agentId));
```

**`withRequiredProperty(key)`** checks that a property key exists
without caring about its value. SQLite: `json_extract IS NOT NULL`.
This covered the remaining sites that filtered by property presence —
"give me nodes that have a `source-memory-id`" rather than "give me
nodes where `source-memory-id` equals X".

The migration touched 11 files across cognition and mindmap-intelligence.
The most affected class was `EmotionRegulationMindMapAdapter` with five
search methods that all fetched 2000 COGNITIVE nodes to find the handful
belonging to one agent's regulation history. The `AppraisalTickParticipant`
had two — one for drive intensity nodes, one for active goals. 
`MindMapDriveSource.evaluate` was fetching 2000 nodes to find a single
drive-intensity record for one agent and one axis.

The interesting cases were the ones that weren't pure filters.
`RecurringThoughtPhase.discoverAgents` groups all nodes by agent-id —
it needs every node that has the property, regardless of value.
`withRequiredProperty("agent-id")` pushes the existence check to the
store while keeping the grouping in Java.
`BehavioralSynthesisPhase.loadExistingAttractorNodeIds` was using
`flatMap(Optional::stream)` to silently skip nodes without a
`caps-node-id` property — the same existence check, expressed as a
map operation that swallowed the absence. After the migration, the
query guarantees the property exists and the code uses `orElseThrow()`
instead, making the invariant explicit.

What this opens up: the cognitive pipeline currently uses properties
as a poor man's type system — `cognitiveKind` is effectively a
discriminator across dozens of node categories. Some consolidation
phases do a single broad fetch and split the result into multiple
streams by kind. That pattern can't be migrated to individual
`withPropertyFilter` calls without multiplying store round-trips.
A multi-value IN-list filter would address it, but that's a separate
concern and the current pattern — one fetch, multiple views — is a
valid tradeoff when the fetch itself is well-bounded.
