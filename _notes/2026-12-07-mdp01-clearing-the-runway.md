---
layout: post
title: "Clearing the Runway"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [biography, extraction, pipeline, quality]
series: issue-1294-reauthor-biographies-aaj
---

# Clearing the Runway

The extraction pipeline has been ready for weeks. The methodology is audited, the richness scorer is wired into the Judge, the dimensional exemplars show authors what RICH versus THIN looks like. What hadn't happened was the actual verification that every prerequisite issue had landed in code — not just closed on GitHub, but present and functional in the codebase.

I spent this session doing that verification, and it was worth it. Three things came out of it that wouldn't have surfaced from a queue scan.

## The False Done

Issue #543 — affinity profile YAML for synthetic agents — was marked done in the queue and closed on GitHub. The extraction side did land: `extract_subject_profile.py` has the prompt, `AffinityProfileHandler.java` imports the data, the tests pass. But the runtime side — the part that actually makes affinities usable by the cognitive pipeline — was never built. No `CognitiveDefaults` field, no derivation pathway in `CognitiveDerivationEngine`, no YAML profile support.

Claude caught this by searching the cognitive-index and cognitive-runtime modules for any reference to "affinity" and finding nothing. The extraction scripts write data that nothing reads.

I unchecked it in the queue and added a comment to the issue. It doesn't block the re-authoring — the extraction scripts already capture affinities from biographies, and the runtime wiring is a separate concern — but calling it done was wrong.

## The Dependency Tangle

Five open issues and three open epics were tangled around the re-authoring work. Untangling them required checking not just GitHub state but actual code:

- **#1158** (situational personality) — code complete end-to-end, never executed. The extraction script, converter, and Java importer all handle `situational_profiles`. No engram.json contains the data. It's a run task absorbed into #1294.
- **#1298** (belief/entrenchment assembly) — code fix landed as part of #1299, in the assembly whitelist at line 1480. The issue body described a bug that was already fixed.
- **#526, #1271, #1276** — three epics whose children were all closed. GitHub didn't auto-close them because epic closure isn't automated. Five minutes of verification, three fewer open items cluttering the landscape.

![Dependency landscape before and after](images/2026-12-07-runway-dependency-landscape.svg)

The "before" picture had eight open issues and three open epics between the pipeline and execution. The "after" picture has #1294 with a clear path and two downstream import tasks waiting behind it.

## The Design

The re-authoring itself is straightforward once the runway is clear. Five subjects, one per session, in order: Frida → Darwin → Napoleon → Marcus → Atticus.

Frida goes first because she's the best-understood subject — the #1302 validation run tested the pipeline format on her, so there's reference material for calibrating what good output looks like. Darwin and Napoleon follow because they have the most to gain: three weak dimensions each (theory of mind THIN in both, plus defense/relationships/habituation ADEQUATE). Marcus and Atticus are the cleanest — one weak dimension each.

The key design choice: extract after each subject, not in a batch at the end. Each subject's richness scores update the corpus matrix, so the Judge for Darwin sees Frida's results. If habituation is still ADEQUATE after Frida, the Judge boosts habituation-related findings for Darwin. The feedback loop only works if the data flows forward.

The success criteria are aggressive: RICH across all 15 dimensions is the target, ADEQUATE is the hard gate, and the corpus matrix should have zero ADEQUATE columns — not just zero THIN. The improved methodology, with its dimension exemplars and writing guidance for weak dimensions, was built precisely to make this achievable.

The next session loads the plan, opens Frida's directory, and starts writing.
