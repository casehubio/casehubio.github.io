---
layout: post
title: "The Data Was There All Along"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [extraction, coverage, pipeline, corpus, measurement]
---

# The Data Was There All Along

I ran the full cognitive extraction pipeline on the Frida Kahlo biography today — the first end-to-end re-run since all the extraction improvements landed (#501 lifecycle, #527 formative experiences, #528 goals). The extraction itself worked better than I expected. The coverage gate did not.

## What the pipeline produced

The numbers tell the story. The baseline engram from November had zero formative experiences. The re-run found 27. The extraction scripts now identify childhood polio, the bus accident, early artistic training, the father's photography apprenticeship — events the old prompts classified as plain observations. The CAPS personality model needs these. Without formative experiences, the entire developmental layer of the character is missing.

Goals went from 113 to 98 across three tiers — strategic (32), tactical (26), thematic (40). Fewer goals, better goals. The old run produced a flat list; the new one assigns need tiers, horizons, feasibility scores, and content domains from the Talevich taxonomy. A new `artwork` entity type appeared (7 nodes) alongside more activities (3→9). Every project node has lifecycle events. All four memory domains are represented: 88 experience, 86 reflection, 63 mood, 19 relationship.

The enrichment pipeline hit 97.7% coverage on experience memories — PAD, OCC emotions, SEC appraisal, action tendencies, sub-thoughts, drive impact, CAPS input activations, and goal impacts all populated. Model coverage reached 100% on drives, SEC dimensions, and sub-thought types. OCC emotions hit 86.4%, missing only fears-confirmed, gloating, and happy-for — emotions that rarely surface in biographical narrative.

## The coverage gate lied

Then I ran the 85-field coverage gate. Node fields: 28.6%. Threshold: 60%. Hard fail.

I nearly started re-engineering the extraction prompts. The report listed 20 gaps. Twenty fields apparently missing from 190 nodes. But something didn't add up — the assembly output had just told me that 97 of 98 goals had tier, horizon, status, urgency, and need_tier populated. How could the checker report those as missing?

Claude dug into it and found the problem was in the measurement, not the data.

The coverage checker looks for `goal_tier` in each node. The assembler strips the `goal_` prefix and writes `tier` — which is what the Java importer expects. The checker was looking for a key that the assembler deliberately removes. The data was there under a different name.

That was 7 of the 20 gaps — all the goal fields. Two more gaps (`edge_confidence`, `edge_validation_tier`) were checking *nodes* for attributes that live on *edges*. All 398 edges had confidence origin and validation tier populated. The checker was looking in the wrong collection entirely.

On the enrichment side, `trait_assignment` was coded as `lambda m: False` — hardcoded to always fail regardless of data. And `relationship_quality` and `relationship_other_agent` were checked against all 256 memories, including 63 mood snapshots and 86 reflections that will never carry relationship fields. Filtering to experience and relationship memories flipped both to passing.

![Coverage gate diagnosis: before and after](images/2026-12-05-coverage-checker-diagnosis.svg)

Fixing nine naming mismatches, two wrong-level checks, one hardcoded False, and two missing domain filters moved the results from failure to passing — without touching a single extraction script or re-running any part of the pipeline. Node fields went from 28.6% to 64.3%. Enrichment went from 66.7% to 75.0%. The data had been there all along.

## The lesson

Coverage gates are valuable exactly because they catch real gaps. But a gate that reports failure is two hypotheses: the data is missing, or the measurement is wrong. When I saw 28.6% on a category where I'd just watched the assembler report full goal coverage, the right response was to diagnose the checker — not to assume the extraction was broken.

The remaining real gaps — traits sparse on non-goal nodes, PAD missing on places and organisations, arousal compression in the enrichment — those are genuine extraction limitations worth filing. But they would have been buried under nine false negatives if I'd taken the report at face value and started re-working prompts that were already producing the right data.
