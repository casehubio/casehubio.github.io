---
layout: post
title: "The First Whole-Graph View"
date: 2026-12-11
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [commissioning, engram, gestation, quality, import, franklin, darwin]
---

# The First Whole-Graph View

The extraction pipeline works passage-by-passage. Each memory is enriched in relative isolation — the LLM sees one passage at a time, with some convergence passes to cross-reference. It produces a solid engram: 15/15 RICH dimensions for every recent subject, hundreds of nodes, edges, and memories with cognitive enrichment across all the CARMA dimensions.

But that engram has never been assembled as a connected graph. Import is the first time.

That matters. When you build the graph for the first time — connect every node, wire every edge, load every memory into one structure — you can see things the passage-level pipeline never could. Two entities extracted from different passages that are obviously the same person. An entity mentioned in eight memories but connected by only one edge. Goal nodes with slightly different wording that should have been merged. Property patterns that hold for 80% of a type's instances but are missing on the rest.

The import phase isn't just "load into stores." It's the first real quality gate on the engram as a connected whole.

## Three Layers, One Report

The import quality gate checks content at three points, all accumulating findings into a single report:

![Three-layer import quality gate](images/import-quality-gate.svg)

**Layer B — during import.** Each import phase validates as it inserts. NodeImportPhase checks Jaro-Winkler name similarity against already-imported nodes — auto-merges above 0.95 within the same subgraph type, flags anything above 0.85 as a candidate. EdgeImportPhase reports dangling edges instead of silently skipping them. MemoryImportPhase deduplicates by normalised text hash. Near-zero cost: the data is already in hand.

**Layer A — after import.** Once the full graph exists, run the whole-graph cross-reference. Merge detection with JW + Jaccard neighbor overlap (the same algorithm the consolidation scheduler uses, same thin-evidence guard). Connectivity gap analysis — entities that appear in three or more memories but have degree one or zero. Evidence gaps — subjects mentioned in only a single memory, so no corroboration is possible during gestation. Schema completeness — property patterns that hold across a type but are missing on some instances.

If anything is critical — more than 10% of edges dangling, structural corruption — the gate blocks. Everything else proceeds with a warning.

**Layer G — during gestation.** The consolidation phases surface further issues that only become visible after derived content is created. `collectGestationFindings()` bridges consolidation signals — merge candidates, decay detection, recurring thought patterns — into the same report. The phases produce `AttentionSignal` objects; the bridge translates them to findings with the right category and severity. Same report, different vantage point.

## Darwin Calibration

I ran Darwin's engram (208 nodes, 575 edges, 438 memories, 15/15 RICH) through the complete gate. 131 findings:

| Category | Count |
|----------|-------|
| Entity ambiguity | 35 |
| Evidence gaps | 75 |
| Schema gaps | 16 |
| Dangling edges | 3 |
| Connectivity gaps | 1 |
| Goal near-misses | 1 |

Gate result: WARN, not BLOCK. The three dangling edges are all references to 'Francis' (Darwin's son) — the extraction produced edges to him but no node. The edge auto-resolver looked for a unique JW >= 0.9 name match among existing nodes, found none — 'Francis' is too common a name fragment to resolve without ambiguity. The 35 entity ambiguities include goal near-misses the extraction pipeline had already flagged but not resolved. The goal near-miss phase found one pair above the 0.7 threshold: "Maintain intellectual partnership and scholarly rigor in marriage" vs "Maintain intellectual integrity and recognize merit in others" at a combined score of 0.733 — close enough to flag, not close enough to auto-merge. The 75 evidence gaps are entities mentioned in only one memory — not necessarily wrong, but each is a point where gestation can't corroborate.

No false CRITICALs, no spurious auto-merges. The thresholds need more subjects to calibrate properly, but Darwin is the right starting point — it's the most mature engram we have.

## Conception vs Gestation

Working through this clarified something I should have stated earlier. The two commissioning phases have distinct roles and they don't overlap:

**Conception** determines *what the synthetic knows*. The biography, the extraction, the enrichment. If a dimension is THIN in the engram, the fix is in conception — a richer biography, a better extraction prompt, a targeted internet search. Gestation can't manufacture what isn't there.

**Gestation** determines *what the synthetic understands about what it knows*. It links, summarises, normalises, crystallises. Merge detection collapses near-duplicates. Edge inference makes relationships explicit that were implicit in memory co-occurrence. Experience graduation promotes repeated patterns to beliefs. CAPS settling crystallises which situations produce which responses. None of this creates new information — it restructures, condenses, and derives from what the engram already contains.

The quality gate sits at the boundary. It's the first time the engram is cross-referenced as a whole, and it produces a gap report that feeds back to conception for the next iteration. The loop closes: conception → engram → import → gap report → conception improvement → richer engram.

## Franklin's First Breath

Benjamin Franklin is the first commissioned synthetic. His engram came out today: 263 nodes, 555 edges, 424 memories from a 60KB biography. Good parity with Darwin on volume, but structurally different — 137 goal nodes (52% of all nodes), reflecting the polymathic sprawl of a mind that jumped between electricity, stoves, satire, diplomacy, institution-building, and moral philosophy.

The edge-to-node ratio is lower than Darwin's (2.11 vs 2.76). The goal sprawl is part of it — 20 near-miss goal pairs that the extraction flagged but didn't merge. The quality gate should catch these. The other factor is that the biography generated more reflections than experiences (182 vs 112), and reflections don't create entity relationships the way experiences do. A broader, shallower biography produces a broader, shallower graph.

The quality gate is now complete — all three layers wired, edge auto-resolution, goal near-miss detection, and dimensional richness checking in place. Franklin's engram is ready to go through the gate and into gestation. The cognitive profile is defined (25 PID-5 facets, disposition axes calibrated for high diversive curiosity and high affiliation), and the pipeline that processes him has its quality muscles.

## The Name Similarity Problem

One thing that fell out of this work: Jaro-Winkler name similarity was duplicated. The consolidation scheduler in `mindmap-intelligence` had its own copy. The import quality gate in `memory-seeding` had another. Same algorithm, same thresholds, different packages — the kind of drift that compounds quietly until someone changes one and not the other.

The fix was to extract it to `mindmap-api` as a shared public utility. Both consumers already depended on `mindmap-api`, so no new dependency edges. Ten consumers across five modules updated in one pass. Small refactoring, but it mattered: the name similarity algorithm underpins merge detection, fuzzy node resolution, edge auto-resolution, and goal near-miss detection. Having one copy means one place to tune thresholds, one place to add improvements, and no silent divergence.

## Also: Lossless Roundtrip

A separate piece of work confirmed that the connectome format roundtrips losslessly. Import Darwin → gestate → snapshot → restore into fresh stores → compare byte-for-byte. All three stores (mindmap, memory, CAPS) survive the cycle intact. The connectome is a faithful representation of the brain state — load it and the being is ready.

This is the foundation for the commissioning pipeline's formed-to-sparked transition. `connectome-0.json` exists as a format and as a proven concept. What remains is making the content inside it worth sparking.
