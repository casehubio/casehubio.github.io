---
layout: post
title: "Queryable Psychological Portraits"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [biography, extraction, aaj-pipeline, engram, cognitive-richness]
series: issue-1294-reauthor-biographies-aaj
---

# Queryable Psychological Portraits

Continuation of [Clearing the Runway](2026-12-07-mdp01-clearing-the-runway.md) — that entry verified the prerequisites; this one is the execution.

---

The Author-Adversary-Judge pipeline ran on all five biographies today. Each biography went through the full two-pass cycle: Author writes omissions, Adversary does a blind scan then challenges the manifest, Judge scores every finding, Author incorporates the INCLUDE items, second Adversary pass on the revised biography, second Judge confirms nothing scores above 0.55. Then the extraction pipeline ran on each revised biography through Vertex AI.

The result: six engrams (the original five plus Hermione Granger, authored from scratch), all scoring 15/15 RICH on the dimensional richness scorer. The corpus went from having THIN and ADEQUATE gaps across four weak dimensions to uniform RICH in a single session.

## What the AAJ pipeline actually fixed

The pre-AAJ engrams had genuine structural holes. Darwin's theory of mind was THIN — zero to three entries across the entire engram. Napoleon's was THIN too. Frida's defense mechanisms scored THIN. These weren't marginal — the extraction pipeline literally produced nothing for these dimensions because the biography text didn't contain material the LLM could extract from.

The AAJ pipeline's value turned out to be in the source material, not the extraction. I ran a before/after comparison on Frida's engram: the pre-AAJ version had **zero** defense mechanism entries, **zero** theory-of-mind entries, **zero** BDI entries. These fields didn't exist in the extraction at all. Post-AAJ: 119 defense mechanisms, 108 theory of mind, 45 BDI entries. And 115 of those 119 defense mechanisms came from memories created from the new AAJ-added passages — not from more aggressive extraction on the same text.

The extraction pipeline didn't get better. It got better input.

## The noise problem

The numbers are strong but noisy. I ran four audit agents in parallel on the completed engrams, sampling actual entries against their source text.

Defense mechanisms: about 30% over-tagged. The LLM treats any cognitive activity by an intellectual figure as "intellectualization" and any productive work after stress as "sublimation." Darwin ended up with 21 supposed defense mechanism types — the standard taxonomy has about 15. The extras are LLM inventions: `procrastination_via_perfectionism`, `investigation`, `manic_activity`.

Theory of mind: about 40% inflated. Napoleon's engram has 533 ToM entries across 322 "targets" — but many targets are abstractions ("the mob," "European monarchs," "Moscow personified as agent") rather than actual person-to-person mental modeling. The core person-to-person entries are solid. The inflation is at the edges.

Marcus Aurelius produced 806 memories — nearly double the other engrams — because his philosophical content triggered massive over-generation of reflection and mood memories during entity synthesis. His experience memory count (91) is actually the lowest in the corpus. And 125 memories have hallucinated junk domains the importer won't recognise.

None of this requires regeneration. The noise is classified — it has types, strengths, and links to source memories. Filtering classified noise at import is a database query. Re-extracting to avoid generating it would mean losing the genuine entries alongside the noise.

## Over-extraction is the right default

This was the non-obvious finding. The engram is a pre-processed index of someone's psychological architecture. The expensive work — reading biographical prose and producing structured cognitive data — is done. The importer's job is selection and mapping, not understanding. It reads structured fields and decides what crosses the quality bar. That's fast, deterministic, and tunable.

Under-extraction — missing a real defense mechanism because the enrichment prompt was too restrictive — requires a full LLM re-run to recover. Over-extraction requires a confidence threshold.

## The pipeline crashed three times on the same bug

The LLM sometimes returns explicit `null` for list fields. Python's `dict.get(key, [])` doesn't protect against this — it returns `None` when the key exists with value None, because the default only applies to absent keys. Five pipelines hit this in three different scripts (`enrich_cognitive.py`, `synthesize_trajectories.py`, `dimensional_richness.py`) at different points during enrichment. The fix was mechanical — `data.get(key) or []` — but the pattern was lurking in every script that iterates over LLM-returned fields. Convention established: always use the `or` coalescing form.

The exit codes were also masked by tee piping. `cmd 2>&1 | tee log` reports the exit code of `tee` (always 0), not the pipeline command. Multiple crashes were reported as "success" by the background task system. I've specced a full observability and recovery system in #1314 — structured JSON-line progress events, 5-layer fault recovery, and UI integration patterns. That work gates the next batch of biographies.

## Hermione Granger

I authored Hermione from scratch alongside the re-authoring work — 9,018 words, 19 passages, covering Hogwarts years 1-7, the parent memory modification, the Horcrux hunt, Malfoy Manor, relationships, and her intellectual identity as defense mechanism. The AAJ pipeline found four items worth including: Dobby's death as the resolution of the S.P.E.W. arc, Luna Lovegood as intellectual foil, the competence-vs-connection contradiction, and the authority/rule-breaking habituation trajectory. The extraction produced a 4.0MB engram at 15/15 RICH.

## Engrams as a standalone concept

The thing that struck me today wasn't the pipeline mechanics — it was what the engrams actually are. Nobody has built structured, queryable, graph-navigable psychological portraits of historical and fictional figures at this depth before. Psychobiography goes deep but produces narrative you can't query. Computational personality profiling is queryable but shallow — Big Five traits, not 15-dimension cognitive models with habituation trajectories and defense mechanism patterns.

The engram format combines depth (15 cognitive dimensions with sub-structure), structure (graph-queryable), longitudinal trajectories, cross-subject comparability, and evidence linking back to specific biographical episodes. Each of those properties exists somewhere. The combination doesn't.

"Show me every time Darwin deployed avoidance as a defense mechanism" returns five episodes across forty years, connected. "Compare Hermione's theory-of-mind accuracy about Ron versus Harry" returns asymmetric scores with evidence. The brain view makes this navigable as a graph. No cognitive engine required for the value to land.

The corpus now has six portraits — four historical (Frida Kahlo, Charles Darwin, Napoleon Bonaparte, Marcus Aurelius), two fictional (Atticus Finch, Hermione Granger). Six more are planned: Confucius, Wu Zetian, Ban Zhao, Genghis Khan, Marie Curie, Margaret Thatcher. The selection is designed for cognitive diversity — not just "interesting people" but people whose psychological architectures are genuinely different from each other. Genghis Khan's moral reasoning operates from premises Western readers can't take for granted. Wu Zetian used the patriarchal system's own tools to break its rules. The comparison matrix at `biographies/docs/engram-comparison-matrix.md` maps all twelve across nine dimensions.

The pipeline is Python — a prototype. The target is 100% Java once the patterns are hardened. #1314 comes first.

| Subject | Words | Engram | Memories | Nodes | Edges |
|---------|-------|--------|----------|-------|-------|
| Frida Kahlo | 11,865 | 5.2MB | 392 | 215 | 535 |
| Charles Darwin | 11,797 | 5.6MB | 438 | 234 | 618 |
| Napoleon Bonaparte | 10,249 | 5.3MB | 425 | 269 | 563 |
| Marcus Aurelius | 9,713 | 7.7MB | 806 | 253 | 639 |
| Atticus Finch | 8,537 | 9.4MB | 985 | 328 | 824 |
| Hermione Granger | 9,018 | 4.0MB | 337 | 188 | 457 |
