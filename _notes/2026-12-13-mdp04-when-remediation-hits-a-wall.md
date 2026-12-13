---
layout: post
title: "When Remediation Hits a Wall"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [concern, remediation, quality, human-review, consolidation, cognitive-graph]
series: issue-1376-pipeline-progress
---

# When Remediation Hits a Wall

The [previous entry](2026-12-13-mdp03-closing-the-remediation-loop.md) described the remediation phase — sending LLM-answerable questions to fill knowledge gaps, resolve orphans, clarify noise. That works when the LLM can actually answer. But sometimes it can't. The LLM returns nothing useful, or the answer contradicts existing evidence, or the entity is genuinely ambiguous. Those outcomes were landing in a transient `RemediationReport`, logged once, then lost.

This is the concern file — persistent tracking for the things remediation couldn't fix.

## The design choice that shaped everything

The issue originally described a YAML or JSON file stored alongside the engram. We went with MindMap store nodes instead. Concerns live in a `concern-registry` subgraph — the same storage, the same query API, the same tenant scoping as everything else in the consolidation pipeline. No file I/O, no path management, no separate serialisation format to maintain.

The trade-off is human readability. A YAML file is something you can open in a text editor. A concern node is something you query through an API. For now, the connectome serialiser already exports the graph as JSON, so the data is accessible — just not as directly browsable as a flat file.

## Three phases, one cycle

![Concern lifecycle and pipeline phase ordering](images/concern-lifecycle.svg)

The implementation splits into three phases that run in a specific order:

**ConcernApplicationPhase** (`@Priority(49)`) runs first. It loads all ACCEPTED concerns — decisions a human has already made — and executes them. `REMOVE_NODE` calls `store.eraseNode()`, which cascades through edges. `KEEP_WITH_CAVEAT` annotates the entity so downstream consumers know it was reviewed and kept despite doubts. After execution, the concern transitions to `APPLIED` — a terminal state that prevents re-application.

**QualityInspectionPhase** (`@Priority(50)`) runs next with a new suppression check. Before emitting findings, it loads all REJECTED concerns and builds a suppression set keyed on `(category, entityIds, descriptionHash)`. Any finding that matches a rejected concern is dropped — it never reaches remediation, never wastes an LLM call.

**QualityRemediationPhase** (`@Priority(51)`) runs last. When it classifies an outcome as UNRESOLVABLE or REMOVAL_RECOMMENDED, it writes a concern node through a `ConcernWriter` collaborator. The writer handles deduplication — same identity key means update the timestamp, not create a duplicate.

The cycle closes on the next pipeline run. Applied recommendations clean the graph before inspection sees it. Rejected findings are suppressed before remediation tries them. New concerns are written for whatever remediation still can't resolve.

## Identity matters more than you'd think

The identity key — `(FindingCategory, SortedSet<entityIds>, descriptionHash)` — took a design review to get right. The initial design used only category and entity IDs. That collides when two different KNOWLEDGE_GAP findings target the same node: "missing birth date" and "missing nationality" would hash identically, and the second would be silently deduplicated against the first. Adding the description hash as a discriminator solves it. Different questions about the same entity become different concerns.

## Stale concerns don't block

Concerns reference entity IDs. Entities get merged, erased, superseded by other phases. If every referenced entity is gone, the concern is stale — `ConcernApplicationPhase` marks it and skips it rather than crashing or trying to erase something that doesn't exist.

This matters because the consolidation pipeline runs multiple passes. A merge in pass 1 can invalidate a concern written in pass 2. The staleness check runs at application time, not at write time — write everything, clean up later.

## What this opens up

The concern file is Phase C of the pipeline cycle. The cycle is: generate → import → gestate → inspect → remediate → concern → re-ingest → converge. Concerns are where the automated pipeline acknowledges its limits and asks for help. Re-ingestion (#1374) feeds the improved graph back through gestation. Convergence is the signal that the cycle is working — each pass should produce fewer concerns than the last.

The human review step is deliberately not blocking. Concerns accumulate. A human reviews them when they choose to. The pipeline keeps running, keeps finding new issues, keeps resolving what it can. The concern registry is the persistent record of what it couldn't.
