---
layout: post
title: "What the Extraction Pipeline Can't See"
date: 2026-12-02
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, extraction, occ, action-tendencies, frijda, taxonomy]
series: issue-1276-pre-extraction-quality-gate
---

# What the Extraction Pipeline Can't See

The cognitive extraction pipeline converts biographical text into structured
psychological data — PAD affect, OCC emotions, SEC appraisals, action
tendencies. It runs an LLM against each memory and trusts the output. But
two gaps have been hiding in plain sight, and they tell different stories
about what an LLM can and cannot classify from text alone.

## The Interruption That Isn't

Frijda's action tendency taxonomy includes nine readiness states. Eight of
them appear in our biographical corpora. One — INTERRUPTION — has zero
instances across 605 memories from two subjects.

The gap looked like a prompt problem, and partly it was. But the deeper
issue is a collision between everyday English and Frijda's technical
vocabulary. When someone reads that Napoleon "interrupted the Directory's
debates at Brumaire," the word *interrupt* is right there in the text. The
LLM classified it as DOMINANCE — seizing control. And it was right to.

Frijda's INTERRUPTION means something specific: the readiness to break off
one's own current activity because it has become boring. Not interrupting
others. Not seizing power. The quiet moment when the drills have become
automatic and you set down the book because you can't absorb another word.

The runtime mapping in `EmotionMapper` handles this cleanly. INTERRUPTION
fires when novelty drops below 0.2 — extreme habituation. It's capped at
0.3 intensity. It's the complement of ATTENDING, which fires on high
novelty. The two are mutually exclusive by construction.

The extraction prompt, though, just listed nine tendency names with no
disambiguation. The LLM had no guidance for distinguishing "bored, breaking
routine" from "asserting control" or "seeking something new." We wrote
three passages that unambiguously describe Frijda's INTERRUPTION — pure
boredom-driven disengagement, no threat, no goal-seeking — and ran them
through the enrichment pipeline.

Before the prompt fix: 0/3 classified as interruption. All went to
approach or avoidance. After adding a trigger-based decision guide to the
prompt — classify by what *causes* the impulse, not where it *leads* —
2-3/3 classified correctly. The remaining variance comes from passages
where boredom and withdrawal genuinely overlap; the LLM sometimes reads
"stopped doing X" as avoidance rather than habituation.

The fix is small: a few lines of disambiguation in the enrichment prompt.
But the finding matters. The 0% coverage wasn't a bug in the taxonomy — it
was a collision between technical vocabulary and natural language that the
LLM couldn't resolve without explicit guidance. And 0% will likely remain
the norm for biographical material, because biographies narrate significant
events, and boredom-driven action shifts are, by definition, not
significant enough to narrate.

## The Emotions We're Throwing Away

The second gap is larger in scope. The OCC normalisation layer enforces 22
canonical emotion types. But the LLM consistently generates finer
distinctions — 65 unique types across both corpora. The normalisation
collapses them: frustration becomes anger, disgust becomes hate, guilt
becomes remorse. Each collapse discards psychological information that the
LLM extracted because it read it in the text.

The question isn't whether these distinctions are real — they are. Guilt
and shame have different action tendencies (reparative approach vs
avoidance/withdrawal), different PAD projections (guilt has higher
dominance), and different CAPS activation patterns. The question is whether
promoting them to canonical types is worth the pipeline cost: a new enum
value, a new PAD entry, a new CAPS teaching signal, updated normalisation
in both Java and Python.

We ran each candidate through five tests:

| Candidate | Placement | Behavioural | PAD | Frequency | Verdict |
|-----------|-----------|-------------|-----|-----------|---------|
| **Disgust** (moral) | OCC | Rejection vs sustained hate | Lower arousal | 14 (2.3%) | Closest candidate — defer |
| **Frustration** | OCC | Persistence vs blame | Lower dominance | 8 (1.3%) | Frequency too low |
| **Guilt** | OCC | Reparative vs withdrawal | Higher dominance | 1 | Too rare |
| **Contempt** | OCC | Dispositional vs event | Distinct | 1 | Too rare |
| **Embarrassment** | OCC | Transient/social | Distinct | 0 | Not generated |
| **Surprise** | Attentional | — | — | 11 | Not OCC — novelty handles it |
| **Interest** | Drive | — | — | 168 | Not OCC — CuriosityDrive handles it |

The placement test filters out the noisiest signals immediately. Interest
(168 occurrences — the most frequent non-canonical type by a wide margin)
is a motivational drive, not an appraisal-based emotion. It already lives
in `CuriosityDrive`. Surprise is an attentional interrupt, already
captured by the SEC novelty dimension and habituation state. Adding either
to OCC would create redundant signals that compete with the subsystems
already handling them.

Of the genuine OCC candidates, only disgust passes all five tests. It's
psychologically distinct from hate (rejection response vs sustained
negative evaluation), occupies a different PAD region (lower arousal), and
appears often enough to matter. But at 2.3% frequency across two corpora,
the impact is marginal. Frustration is the other contender — genuinely
different from anger in its action tendency (persistence without blame
attribution) — but at 1.3%, the evidence isn't strong enough to justify
the pipeline cost.

The decision: no vocabulary changes before the final pipeline re-run.
Disgust is the first candidate to revisit when more corpora are available
and the frequency data is more robust.

## What Connects These Two

Both findings are about the same structural problem: the extraction
pipeline runs an LLM against text and trusts the classification. When the
LLM's vocabulary and the taxonomy's vocabulary diverge — "interrupt" in
English vs INTERRUPTION in Frijda; "frustration" in common usage vs the
OCC compound model — the pipeline silently misclassifies or discards.

The fix for action tendencies was disambiguation in the prompt. The fix
for OCC emotions is accepting that the current normalisation is good
enough at this corpus scale, while documenting exactly where the
information loss happens so the decision can be revisited with more data.

Both are pre-extraction quality gates — work that had to land before the
single final re-run of the pipeline. Two down, three to go.

![Evaluation flow for OCC vocabulary enrichment](images/occ-evaluation-flow.svg)
