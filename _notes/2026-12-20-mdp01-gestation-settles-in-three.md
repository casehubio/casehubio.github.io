---
layout: post
title: "Gestation Settles in Three"
date: 2026-12-20
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [consolidation, idempotency, convergence, gestation, testing]
---

# Gestation Settles in Three

The convergence loop in the pipeline cycle (#1370) needs gestation to be idempotent — run it again, get the same graph. I expected at least one or two phases to be duplicating on re-run. They weren't.

All six structural consolidation phases — ExperienceConsolidation, SubThoughtConsolidation, BehavioralSynthesis, MergeDetection, SchemaDiscovery, Retokenisation — are already idempotent for normal re-runs. The cursor mechanism (each phase persists a forward-only read position on a sentinel node) means a second run finds no new data. But the more interesting finding: even with the cursor forcibly reset, the content-based guards hold. ExperienceConsolidation's `absorbed` set (built by scanning `source-memory-id` on existing graduated nodes) catches every previously processed memory. SubThoughtConsolidation's graduated flags on individual memory attributes prevent re-accumulation past the graduation threshold.

No production code changed. The phases were already doing the right thing.

## What Three Passes Actually Produce

The convergence profiling on the Darwin biographical engram told a clearer story than I expected.

![Convergence profile showing three productive passes, one cleanup, then stability](images/2026-12-20-convergence-profile.svg)

Passes 0–2 are where the work happens. ExperienceConsolidation graduates ~50 memories per pass into cognitive nodes, creating thousands of entity-linking edges. BehavioralSynthesis crystallises 168 attractors in pass 0, declining to 69 by pass 2 as the unprocessed pool shrinks. MergeDetection catches duplicates introduced by earlier phases — 10 merges per pass in passes 1 and 2.

Pass 3 is cleanup: three final merges. Passes 4 onward produce zero structural change. Quality metrics plateau at pass 2 — orphan ratio 33%, 944 traited nodes, zero contradictions — and stay exactly there through pass 9.

The batch-size limits drive the multi-pass convergence. ExperienceConsolidation processes ~50 memories per tick. With ~150 qualifying memories in the Darwin engram, it needs three passes to exhaust the pool. BehavioralSynthesis processes fewer attractors each pass because fewer unprocessed cognitive nodes remain. Cross-phase dependencies add one more: SubThought graduation in pass N feeds BehavioralSynthesis in pass N+1, which feeds MergeDetection in pass N+2.

Three productive passes, one cleanup, then done.

## The Noise That Masks Convergence

There's a catch. `PhaseOutcome.totalMutations()` never reaches zero — it reports ~275 mutations per pass indefinitely. SchemaDiscoveryPhase unconditionally overwrites schema properties on type nodes every pass, reporting `nodesUpdated` even when the values haven't changed. This masks real convergence. The existing `settledGraphRemainsStable` test checks `convergenceResult.converged()`, which checks `totalMutations() == 0` — it has never actually executed its assertion body. Dead code that looked alive.

The fix was conceptual, not mechanical. `PhaseOutcome.structuralMutations()` excludes `nodesUpdated` — it counts only what changes the graph's topology: nodes added, edges added, nodes merged, nodes removed. Structural convergence happens cleanly at pass 4. The property-level noise is a minor performance issue (unnecessary writes) worth fixing separately, but it doesn't affect correctness.

## The Round-Trip That Diverged

The LLM convergence test — gestate, serialize the enriched graph via `EngramSerializer`, re-import into fresh stores, re-gestate — was supposed to show diminishing deltas. It showed the opposite. Cycle 2 produced more mutations than cycle 1.

Two causes. `EngramSerializer` converts `-` to `_` in memory attribute keys during serialisation. The importer doesn't reverse it. So `sub-thought-graduated-0` becomes `sub_thought_graduated_0` after the round-trip — invisible to SubThoughtConsolidation's guard, which checks the original key name. And the serialiser exports everything — cognitive nodes, behavioral attractors, sentinels — not just entity nodes. The re-import creates a much larger input that the consolidation phases treat as fresh data.

But the deeper issue is simpler: gestation doesn't create entities. It derives cognitive and behavioral structure *from* entities. Exporting the derived structure and re-importing it doesn't test convergence — it tests serialisation fidelity. The real convergence loop in #1370 is about *generation* improvement (better prompts, better extraction), not gestation re-runs. The 3+3 contract already proves gestation settles.
