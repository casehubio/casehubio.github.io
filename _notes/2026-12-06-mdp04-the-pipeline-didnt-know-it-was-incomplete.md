---
layout: post
title: "The Pipeline Didn't Know It Was Incomplete"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [methodology, extraction-pipeline, quality, measurement]
---

# The Pipeline Didn't Know It Was Incomplete

The extraction pipeline had 12 steps. The quickstart documented 8. The methodology prescribed 35 checklist items; the field registry tracked 91 fields. Four prescribed items had exactly one implementing script — and that script wasn't called by anything.

I found this by tracing, not by guessing. The difference matters.

## What the audit uncovered

The session started with a straightforward audit: read the methodology docs cover to cover, verify every pipeline step has documentation and every methodology section has an implementation. The quickstart was the first casualty — it described a single-pass pipeline when `run_pipeline.sh` runs a convergence loop. Six steps were missing entirely: chunking, backfill enrichment, the reference overlay, trajectory synthesis, dimensional richness scoring, and the convergence loop itself.

The worked example in §7 had wrong section references throughout — residual from a renumbering that moved Phase 2 enrichment items from §3 to §4. Ten headings in the example said `3.1`, `3.2`, `3.3`... when the actual sections they referenced were `4.1`, `4.2`, `4.3`.

Two recently added pipeline steps — trajectory synthesis and dimensional richness scoring — had no methodology coverage at all. Both scripts existed and ran correctly. Neither had a section explaining what they did or why they existed. I added §8.0b and §8.5.

## The near-miss

Then I hit `extract_subject_profile.py`. It wasn't called by `run_pipeline.sh`. It wasn't mentioned in any doc. It wasn't imported by any other script. By every surface indicator, it was dead code — a predecessor superseded by `enrich_cognitive.py` when moral reasoning and defense mechanisms got per-passage extraction.

My first instinct was to flag it for deletion. I didn't, because the methodology doc prescribes four subject-level assessments — §4.25 Moral Foundations, §4.26 Defense Mechanisms, §4.28 Decision-Making, §4.29 Affinity Profile — and I hadn't yet verified where those were implemented.

![Tracing the near-miss](images/2026-12-06-tracing-near-miss.svg)

The trace told a different story. `enrich_cognitive.py` captures moral reasoning and defense mechanisms per-passage — foundation/direction/strength for each episode. That's complementary, not redundant. The subject-level synthesis — Haidt's six foundation scores aggregated across the full biography, Vaillant's defense hierarchy with primary/secondary/maturity classification — lives only in `extract_subject_profile.py`. Decision-making profiles and affinity profiles have no per-passage equivalent anywhere.

Deleting it would have silently dropped four prescribed methodology items. The pipeline would have continued to run. The engrams would have been structurally valid. Nobody would have noticed the missing fields until someone tried to import a biography and found that the cognitive defaults derivation had no moral foundations data to work with.

I wired it in as Step 5e and added the four missing fields to the field registry. The registry went from 91 to 99 fields.

## Measurement-driven improvement

The richness scorer produced the evidence that drove the rest of the session's work. When I added dimension exemplars to the authoring methodology — RICH vs THIN contrasts for all 15 cognitive dimensions, plus expanded writing guidance for weak areas — the scorer's corpus matrix told me exactly which dimensions to focus on: theory of mind (THIN in 2 of 5 corpora), defense mechanisms (THIN in 1, ADEQUATE in 2), habituation (ADEQUATE in 2), relationships (ADEQUATE in 2).

The three-agent Author→Adversary→Judge pipeline had never been executed before this session. I ran it on the Frida Kahlo biography. The Author identified 13 intentional omissions. The Adversary found 15 gaps in a blind scan, then challenged 4 of the Author's justifications. The Judge scored all 22 findings across 9 dimensions and produced verdicts: 8 INCLUDE, 13 DISCRETION, 1 OMIT.

The corpus coverage boost — adding +0.05 to the composite score per weak corpus dimension served, up to +0.15 — elevated three items from DISCRETION to INCLUDE. All three served genuinely weak dimensions. The thresholds (0.55 for INCLUDE, 0.35 for DISCRETION) produced 36% selectivity, which feels right: the pipeline catches important gaps without accepting everything the Adversary flags.

## Closing the loop

The last piece was wiring the feedback loop itself. The scorer now auto-snapshots the existing richness report before overwriting it, runs regression detection against the baseline, and refreshes the corpus-wide coverage matrix after each pipeline run.

![Feedback loop](images/2026-12-06-feedback-loop.svg)

The regression detector compares each dimension's grade against the baseline. RICH→ADEQUATE or ADEQUATE→THIN is a regression — the script exits with code 1. Within the pipeline, regressions are advisory (the pipeline continues), but the exit code is there for CI or manual gating.

This closes the loop from the design spec's Phase 7: the scorer measures, the coverage matrix feeds the Judge, the Judge's decisions influence re-authoring, and the scorer measures the result. When all 5 biographies are re-authored through the three-agent pipeline, every iteration will have measurement evidence showing whether quality improved or regressed.

The near-miss with `extract_subject_profile.py` is the session's sharpest lesson. Surface indicators — not called, not documented, not imported — all pointed to dead code. The methodology doc was the counter-evidence. Tracing the prescribed fields through every script in the pipeline is the only way to know whether a capability is missing or redundant. Guessing gets you a clean directory and a silently broken pipeline.
