---
layout: post
title: "The Quality Mirror"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [inception, quality-review, engram, dimensions, llm-review]
series: issue-1338-inception-pipeline
---

# The Quality Mirror

*Continues from [The Gestation Bridge](2026-12-09-mdp01-the-gestation-bridge.md).*

The inception pipeline imports an engram and produces a connectome. But how do you know the connectome is any good? An engram might import cleanly — no errors, all fields mapped — and still produce a cognitive state that's incoherent. CAPS weights that contradict the personality. Affect trajectories that jump without cause. Rich graph regions with no memories backing them.

I wanted a quality gate that could reason about the holistic state, not just check individual fields.

## Import as Simulation

The first insight was reframing what import does. The engram is the portable artifact — the compressed biographical identity. Import isn't the end goal. It's a simulation: populate in-memory stores, run consolidation, see what comes out. If the result is incoherent, fix the engram and re-import. The stores are disposable. The engram is what persists.

This flipped the pipeline's purpose. Instead of "import and hope," it became "dry-run, review, improve, repeat until the quality gate passes." The import becomes a compiler. The review is the test suite. The engram is the source code.

## Dimensional Review

I considered the AAJ (Author-Adversary-Judge) pattern we use for biography authoring. Three agents, adversarial tension, blind scans. It works for reviewing prose because the Author has intentional omissions the Adversary can challenge. But store-level review is different — there's no subjective editorial intent to challenge. The import is mechanical. Both agents would see the same data.

We went with dimensional review instead. Eight dimensions, each querying the stores for a specific quality aspect, each producing a structured document an LLM reviews independently:

| Dimension | What it checks |
|-----------|---------------|
| Graph Structure | Orphans, isolated subgraphs, missing bridges |
| Entity Richness | Thin entities with few edges or properties |
| Memory Coverage | Entities without experience memories, domain gaps |
| CAPS Coherence | Weights aligned with personality disposition |
| Affect Trajectory | PAD history plausible given life events |
| Goal Structure | Goals connected, decomposed, with horizons |
| Relationship Web | Key entities have relationship records |
| Temporal Coherence | Lifecycle dates consistent, ordered |

A ninth pass — cross-cutting — takes the summaries from all eight and checks for inter-dimension contradictions. CAPS attractors that don't match the emotional history. Goals that contradict the personality. Rich graph regions with no memory backing. Cross-cutting findings are CRITICAL by default.

![Review pipeline flow](images/review-pipeline-flow.svg)

## The Quality Gate

Each dimension gets a grade: STRONG, ADEQUATE, WEAK, or CRITICAL. The derivation is mechanical — any CRITICAL finding makes the dimension CRITICAL, two or more WEAK findings make it WEAK. The gate passes when no dimension is CRITICAL and at most one is WEAK.

When the gate fails, an improvement pass runs. The LLM receives all findings with severity WEAK or above and produces corrections as JSON patches against the original engram. `EngramPatcher` merges them, preserving source-only fields (provenance metadata the stores can't reconstruct). The patched engram goes back through the full loop — fresh stores, fresh import, fresh review. Maximum two iterations. If it still fails, the engram needs human attention.

## The Inverse Problem

The improvement loop needed an `EngramSerializer` — the inverse of `EngramImporter`. Fourteen phases that read JSON and populate stores; now a serializer that queries stores and produces JSON. The core fields (nodes, edges, memories with key attributes) round-trip cleanly. The complex enrichment formats (OCC emotions as comma-delimited type:intensity pairs, sub-thought indexed attributes) are a reversal I deferred — the improvement pass works against the original engram bytes, not the serialized store state, so the full inverse isn't needed yet.

## What This Opens

The review pipeline is the last piece before inception quality scoring (#1343) — numerical metrics per dimension that can be tracked across subjects and over time. Beyond that, the dimensional structure maps naturally to a quality dashboard: per-subject radar charts showing which dimensions are strong and which need work. The cross-cutting pass is where the most interesting findings will come from — it's the only review that can see the whole state at once.

The practical immediate use: run Darwin's engram through the review pipeline with a real LLM and see what it finds. The mock-LLM tests prove the plumbing works. The findings from a real review will tell us whether eight dimensions is the right number, whether the prompts surface real issues, and whether the improvement loop actually closes gaps.
