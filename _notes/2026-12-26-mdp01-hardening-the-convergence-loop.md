---
layout: post
title: "Hardening the Convergence Loop"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [consolidation, convergence, merge-detection, entity-resolution, pipeline]
---

# Hardening the Convergence Loop

The gestation pipeline runs phases in priority order — graduation, merge detection, schema discovery, enrichment — then checks `structuralMutations()` to decide whether another pass is needed. If that number is zero, the loop stops and the pipeline's work is considered converged. Four things about that loop were fragile, and we fixed all four today.

## The invisible enrichment problem

The worst of the four was `KnowledgeEnrichmentPhase`. It runs at Priority 200, after merge detection (160) and graduation (50). When it creates nodes — filling gaps the `InformationGapDetector` found — those nodes need to go through merge detection to catch near-duplicates, and through graduation to earn their place in the graph. That happens on the next pass. The problem: enrichment used the default `runWithOutcome()`, which returns `PhaseOutcome.ZERO` regardless of what `run()` actually did.

If enrichment created five nodes on the final pass, the convergence check saw zero structural mutations. The loop stopped. Those five nodes sat in the graph unmerged and ungraduated — permanently.

![Convergence enrichment gap — before and after](images/2026-12-26-convergence-enrichment-gap.svg)

The fix is mechanical: override `runWithOutcome()` to count the entities and relationships `extractor.apply()` actually created, and report them as `nodesAdded` and `edgesAdded`. The convergence loop sees the structural mutations and runs another pass. The enrichment products go through merge detection and graduation like everything else.

## Alias shortcuts and the father-son problem

`MergeDetectionPhase` has an alias-matching shortcut: when two nodes share an exact alias (case-insensitive), the combined score gets bumped to 0.9, which is the auto-merge threshold. The thin-evidence guard — the check that says "wait, these nodes have no shared neighbors, maybe they're not the same entity" — explicitly excluded exact alias matches. The logic was: if someone's name is literally another node's alias, they must be the same entity.

Robert Darwin (Charles's father) and Charles Robert Darwin disprove that assumption. If BioML generates "Robert Darwin" as an alias for the son, the father's *name* exactly matches the son's *alias*. The old code auto-merged them without looking at their neighbors.

The fix adds a semantic guard: alias exact-match only reaches auto-merge when the two nodes share at least two neighbors. With neighbors present but fewer than two shared, the score caps at the review threshold — flagged for human review, not auto-merged. When neither node has any neighbors at all, auto-merge is preserved — there's no contradicting evidence, and the alias is the strongest signal available.

## Convergence invariant and defensive tests

`structuralMutations()` excludes `nodesUpdated` from its count. This is by design — `SchemaDiscoveryPhase` always reports ~275 `nodesUpdated` per pass even when the values haven't changed, because it overwrites schema properties unconditionally. If `nodesUpdated` counted as structural, the loop would never converge.

The invariant was correct but undocumented and untested. If a future phase accidentally counted a no-op rewrite as `nodesAdded` instead of `nodesUpdated`, convergence would silently break. We added tests that make the contract explicit: an update-only pass has zero structural mutations, `plus()` preserves the invariant when combining phases, and the convergence result type uses `structuralMutations`, not `totalMutations`.

## Entity resolution and the 0.95 cliff

`FuzzyNodeResolver` compared names with Jaro-Winkler at a 0.95 threshold. "On the Origin of Species" vs "The Origin of Species" scores ~0.93 — just below the cliff. Rather than lowering the threshold everywhere (which admits false matches on short names like "Emily" vs "Emile"), we added a normalisation layer: lowercase both strings and strip leading articles before comparing. The normalised comparison catches title variants at score 1.0, while the raw threshold stays at 0.95 for safety.

We also extended `extractCandidateTerms()` to emit lowercase bigrams. The old heuristic only extracted consecutive capitalised words — it caught "Charles Darwin" but missed "natural selection". The bigrams feed into the existing `store.search()` path, which only returns results for terms that actually exist in the graph, so the noise cost is bounded.

These are all small changes individually — a few lines each. But they close gaps that compound: an unmerged duplicate inflates entity counts, which inflates edge inference, which inflates the next pass's work, which delays convergence. The pipeline is a feedback system; a gap anywhere propagates everywhere.

Level 2 starts next session: running Darwin end-to-end against these fixes to see whether the numbers actually improve.
