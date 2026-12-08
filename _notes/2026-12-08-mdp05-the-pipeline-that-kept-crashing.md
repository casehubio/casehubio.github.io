---
layout: post
title: "The Pipeline That Kept Crashing (and the Wrong Repo)"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [pipeline, observability, fault-recovery, python, extraction]
---

# The Pipeline That Kept Crashing (and the Wrong Repo)

The cognitive extraction pipeline runs for 30-60 minutes per biography through multiple LLM calls. During a re-authoring session last week, five pipelines crashed on the same bug at different points. The root cause was `dict.get(key, [])` — which does not protect against explicit `None`. When an LLM returns `{"theory_of_mind": null}` instead of omitting the field, `dict.get("theory_of_mind", [])` returns `None`, not `[]`. The iterator crashes. Five biographies, five crashes, five manual restarts with no structured record of which items failed or where.

The pipeline also emits unstructured stdout like `[85/127] p-012: Marcus Aurelius developed...` — human-readable but useless for a UI. And recovery works at step granularity: if enrichment crashes at item 85, the manifest says the step isn't complete. On restart, the script internally checks which memories already have enrichment data, but that recovery logic is embedded per-script, not in the pipeline framework.

## What we built

Three new modules and changes across the pipeline scripts:

**`pipeline_safety.py`** — three functions that handle the None crash class. `safe_list(data, key)` does what `dict.get(key, [])` should have done: returns `[]` when the key is absent, when the value is `None`, and when the value is `False`. It also wraps a stray dict in a list — LLMs sometimes return `{"type": "X"}` where `[{"type": "X"}]` was expected. `safe_dict` is the dict equivalent.

**`pipeline_events.py`** — a JSON-line event emitter. Twelve event types (pipeline/pass/step/item lifecycle) appended to `progress.jsonl`. Each line is self-contained JSON with a timestamp. A UI can tail it, a dashboard can poll the manifest, or a WebSocket bridge can forward the stream. The pipeline itself computes no ETAs — it emits the data, consumers do the math.

**Enhanced manifest tracking** in `pipeline_state.py` — the manifest now carries a `current_step` block with `items_done`, `items_total`, `last_item_id`, and lists of errors and skipped items. Completed steps archive their tracking data before clearing, so error/skip history survives across the full run.

The recovery is layered:

![Pipeline fault recovery layers](images/2026-12-08-pipeline-fault-layers.svg)

The existing `call_llm_with_retry` in `llm_utils.py` already handled Layer 1 — transient API failures with exponential backoff. What was missing was everything above: tracking which items failed, skipping instead of crashing, resuming from the right point, and CLI flags for targeted re-runs. `--retry-failed` now clears the steps containing errors from the manifest and re-runs them. `--restart-from enrich_cognitive` clears that step and everything after it.

The `safe_list`/`safe_dict` sweep touched every LLM-consuming script. The reviewer caught that I'd missed `related_entities` in `enrich_entity.py` — the exact field that caused the original five crashes. That one was satisfying to find in the review rather than in production.

## The wrong repo

I committed all seven implementation commits to `casehub-mosaic` — the UI project. The pipeline scripts are in `neocortex/biographies/scripts/`, which is the actively developed copy. Mosaic had a stale copy from months ago, missing twelve scripts that neocortex had added since the split. I found the mosaic copy first, assumed it was canonical, and never checked neocortex.

It got worse: I'd `cd`'d into the mosaic scripts directory to run pytest, which shifted my shell's working directory. The lifecycle tooling resolves project context from `cwd` — so every subsequent pipeline command routed to mosaic instead of neocortex, with no way to detect the mistake.

The fix: redo all the work against neocortex's versions of the files (which were substantially different — more enrichment fields, `llm_utils.py` with retry already wired, 22 checklist items vs mosaic's 14), then delete every Python pipeline script from mosaic. The stale copies had no remaining value.

## What I'd do differently

Check the target repo before writing a single line. The CLAUDE.md references mosaic's `examples/cognitive-workbench/` — that reference is now stale and should be updated. And never `cd` during a session. Absolute paths or nothing.
