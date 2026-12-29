---
layout: post
title: "The Leveller"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [biographical-pipeline, evaluation, cognitive-architecture]
---

# The Leveller

The biographical pipeline takes a subject — a person, real or fictional — and
produces a cognitive engram: beliefs, fears, goals, relationships, emotional
patterns, all structured for the CARMA engine. It works well for Darwin. Darwin
is the kind of subject LLMs know deeply: thousands of pages of training data,
well-documented inner life, centuries of scholarship.

The open question was whether the pipeline falls apart for someone the model
barely knows.

We ran 14 subjects through the pipeline, from Darwin and Napoleon down to
Ban Zhao — a Han Dynasty scholar most people haven't heard of — and three
fictional characters. We grouped them into familiarity tiers (High, Medium,
Low, Fictional) and compared stage-by-stage metrics: how many entities the
extraction found, how many memories the enrichment produced, how much cognitive
structure the final engram contained.

The headline: all 14 subjects score 15/15 RICH across all 15 cognitive
dimensions. Ban Zhao scores the same as Darwin. Wu Zetian scores the same as
Napoleon.

That result was suspicious. RICH is a coarse grade. Two subjects can both score
RICH while one has deep, specific content and the other has formulaic filler an
LLM could produce about anyone. So we dug deeper.

![Funnel comparison across familiarity tiers](images/oq3-tier-funnel.svg)

The funnel comparison told the real story. The Low tier starts modestly smaller
at extraction — 359 entities on average versus 423 for High. That gap is
proportional to slightly shorter biographies (10,948 words versus 11,430). But
the extraction-to-assembly memory ratio is stable across all tiers: 1.12 to
1.16. The pipeline multiplies memories at the same rate regardless of starting
size.

More telling: within-tier variance dominates between-tier variance. Genghis Khan
and Marcus Aurelius are both Medium tier — one has 291 entities, the other has
593. That 2x spread within a single tier dwarfs the 1.18x difference between
tier means. The subject's specific biography matters more than how much the LLM
knows about them.

The enrichment stage is where it gets interesting. Coverage percentages — the
fraction of memories that receive PAD scores, CAPS inputs, drive impacts — are
nearly identical across all tiers. High tier: 93% with CAPS inputs. Low tier:
92%. The difference is noise.

This is the pipeline's trick, and I think it reveals something worth naming.
The enrichment stage is a **leveller**. It processes each memory independently,
asking the LLM to annotate the text with cognitive structure — what emotions
does this episode carry, what drives does it satisfy, what distortions does
it reveal. That annotation depends on the LLM's ability to reason about *the
text in front of it*, not its parametric recall of the subject. A well-written
passage about Ban Zhao's grief is just as rich in cognitive structure as a
passage about Darwin's anxiety.

The subject-swap test confirmed it. We sampled 36 memories across tiers and
asked: could this memory belong to a different subject? Zero could. Ban Zhao's
sub-thoughts reference gender constraints specific to her era. Wu Zetian's
cognitive distortions are court-politics-specific. The content is as particular
as Darwin's.

The architectural reason this works: the pipeline separates knowledge retrieval
from cognitive annotation. The authoring stage is where parametric recall matters
— the LLM writing the biography has less to draw on for obscure subjects. But
the three-agent quality pipeline (Author, Adversary, Judge) forces thoroughness.
The result is a slightly shorter biography, not a thinner one. Everything
downstream of authoring — extraction, enrichment, assembly — operates on
the text, not on the model's memory.

I didn't expect this result to be so clean. The assumption behind the original
issue was that lesser-known subjects would produce structurally thinner engrams.
The pipeline's separation of concerns makes the question almost moot: once a
decent biography exists, the cognitive machinery doesn't care who it's about.

The implication for the broader system: the pipeline's ceiling isn't parametric
recall. It's biography quality. If the authoring stage produces rich, specific
prose — which the adversarial review process forces — the rest of the pipeline
handles the rest. The bottleneck, if one exists, is upstream of neocortex
entirely: in the source material that feeds the authoring stage. Source injection
(issue tracking this separately) would push that ceiling higher for all subjects,
not just obscure ones.
