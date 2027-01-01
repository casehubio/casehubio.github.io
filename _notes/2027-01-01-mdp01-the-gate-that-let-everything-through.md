---
layout: post
title: "The Gate That Let Everything Through"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, graduation, evidence, pipeline, testing]
---

# The Gate That Let Everything Through

The graduation scorer is supposed to filter experience memories — keeping the ones with structural
evidence in the knowledge graph, letting the rest wait for corroboration. For biographical memories
imported from the engram, it was doing nothing. Every one of the 142 Darwin experiences scored
between 0.5 and 0.98 against a threshold of 0.3. The scorer selected nothing. It rested entirely
on the model's own confidence, which is exactly what the scorer was built to replace.

The root cause was a missing attribute. The scorer looks for a `subject` attribute on each memory
to find the entity it's about, then checks whether that entity exists in the knowledge graph. Both
biography paths — `MemoryImportPhase` (engram import) and `BiomlCompiler` (generation pipeline) —
set the subject as the memory's *owner* but never as an *attribute*. The scorer couldn't find it,
gave up, and exempted the memory from the corroboration gate entirely.

## The fix that wasn't enough

Passing the subject attribute through was straightforward. `MemoryImportPhase` had `"subject"` listed
in its structural fields — fields it deliberately excludes from passthrough — but never extracted it
into the attribute map. One `putIfPresent` call. `BiomlCompiler` needed the same attribute set
across twelve memory creation points.

But fixing the data path exposed a second problem. With subject now set, the scorer found the entity —
Darwin himself — and computed its evidence. The trouble: 138 of the 142 memories are about Darwin.
They all get the same mention count and the same relationship count. The scorer still couldn't
discriminate between them. Worse, the corroboration gate now kicked in where it hadn't before. It
requires at least two other memories to agree on the same proposition before any one of them passes.
Most biographical memories stand alone — they describe distinct episodes, not repeated observations
of the same thing. The gate went from letting everything through to rejecting almost everything.

![Graduation evidence flow — before and after](images/2027-01-01-graduation-evidence-flow.svg)

## Related-entity corroboration

The answer was in the data the memories already carried. 124 of 142 Darwin memories list other people,
places, and concepts in a `related-entities` attribute — FitzRoy, Henslow, the Beagle, Galápagos,
Plymouth. The question isn't whether Darwin exists in the graph (of course he does). It's whether the
specific entities *this memory* references exist in the graph. A memory about "Darwin meeting FitzRoy in
Plymouth" has structural evidence if FitzRoy and Plymouth are graph nodes with edges. A memory about
"Darwin feeling anxious" with no related entities has none.

The implementation adds `relatedEntityEvidence()` to `ExperienceConsolidationPhase`. For each entity
in `related-entities`, it checks the mention cache and the graph for relationship edges. When related
entities provide evidence, the memory bypasses the inter-memory corroboration gate — its evidence
comes from the graph structure, not from other memories agreeing with it.

The result: post-gestation nodes dropped from ~1200 to ~920. Edges from ~15,000 to ~2,900. Cognitive
graduated nodes from ~150 to ~79. These aren't regressions — they're the scorer doing what it was
always supposed to do. The memories that pass now have structural grounding. The ones that don't are
waiting for evidence, not waved through on self-confidence.

## Automated parity

The engram comparison was the third piece. `EngramComparisonTest` loads the Java and Python engrams
and compares them per dimension: nodes by subgraph, edges, memories by domain, personality frameworks.
Thresholds live in `parity-thresholds.json` so they ratchet up as each issue in the series lands.

![Engram parity by dimension](images/2027-01-01-parity-dimensions.svg)

The Java pipeline already leads on nodes (153%) and reflections (133%), trails on edges (59%) and
goals (10%), and is roughly level on total memories (82%). The edge vocabulary is almost entirely
disjoint — different edge types from different extraction approaches. That's a future issue, not a
regression.

The test that caught the starting problem — tests dirtying the working tree — was the simplest of the
three. `DarwinJavaPipelineTest` and `DarwinGestationTest` both wrote their output files into the
committed `biographies/darwin/` directory. Every test run left `git status` dirty. The fix: write to
`target/` instead. The committed files become deliberate baselines, not accidental artefacts of the
last build.

The graduation scorer now has teeth. The engram comparison catches regressions mechanically. And the
test suite leaves the working tree clean. Three issues that fit together — each one needed the others
to make sense.
