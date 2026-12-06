---
layout: post
title: "The Author Doesn't Know What They Left Out"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognitive-extraction, methodology, biography-authoring, goal-dedup]
series: issue-577-napoleon-corpus-import
---

# The Author Doesn't Know What They Left Out

I started this session fixing goal deduplication. The extraction pipeline was producing 98-126 goals per biography, well above the 60-goal threshold. The mechanical dedup (Jaro-Winkler string matching) caught exact duplicates, and an LLM pass was supposed to catch the rest. It wasn't. The LLM was only seeing 20 of 208 near-miss pairs due to a truncation bug, and it was classifying them one pair at a time without seeing the full cluster.

The fix had two parts. First, cluster near-miss pairs into connected components using union-find, then send each full cluster to the LLM. Instead of "are these two goals the same?", the prompt becomes "here are 13 similar goals, which are genuinely the same?" The LLM makes better decisions with full context. Second, a semantic sweep: after the text-similarity clustering, send all remaining goals to the LLM and ask for conceptual duplicates the string matching missed entirely. "Transform physical suffering into artistic expression" and "Process emotional trauma through artistic expression" look different to Jaro-Winkler but mean the same thing to anyone who reads them.

Frida's goals went from 104 to 67. Darwin's from 126 to 85. The pipeline stopped over-generating.

That was the planned work. What happened next was more interesting.

## The biography gap

We added two new corpora: Atticus Finch and Marcus Aurelius. Writing their biography source documents exposed a gap in the methodology. The extraction methodology had 2,500 lines prescribing how to extract a cognitive model from biographical text, but zero lines about what makes good biographical text in the first place. The pipeline can't extract what the source doesn't contain. If the biography is thin on Theory of Mind material, the engram will be thin on Theory of Mind. If the biography never shows habituation trajectories, no habituation will be extracted.

We wrote a §0 — Biography Source Authoring — prescribing 15 cognitive richness dimensions, 10 passage types, and writing style guidance. Then we wrote the new biographies. Then we ran an adversarial gap review across all five corpora.

The adversarial reviewer found 5-7 "should add" items per biography. Per biography. Even the ones we'd just written with the new guidance. Napoleon was missing Talleyrand — arguably the most important political relationship of his reign. Darwin's biography spent 20% of its word budget repeating the same emotional pattern (disinterested happiness for friends) while leaving Theory of Mind and habituation nearly empty. Marcus Aurelius's Meditations contain recognisable cognitive distortions — catastrophising dressed as philosophy — that the biography treated as wisdom instead of identifying as biased thinking.

The finding that stuck: the habituation dimension was thin across all five biographies. Every author made the same blind-spot decision independently.

## Three agents, not one

The pattern was clear. A single author can't see their own omissions. They made scope decisions during writing — hundreds of them — and each one felt reasonable in the moment. "I didn't include Talleyrand because the internal states aren't documented." "I focused on Hooker because the friendship material was rich." These are defensible choices. They're also wrong in the aggregate, because nobody is tracking what's accumulating in the gaps.

![Authoring Quality Pipeline](images/2026-12-06-authoring-pipeline.svg)

The fix is separation of concerns. Three agents:

**The Author** writes the biography and produces an omissions manifest — a structured record of what was deliberately excluded and why. This captures scope decisions at writing time, when the reasoning is still fresh.

**The Adversary** reads the biography without seeing the manifest first (a blind scan), identifies gaps, then reads the manifest and challenges the author's justifications. Two phases: find what's missing, then argue about whether the author's excuses hold up. The blind scan is load-bearing — if the Adversary reads the manifest first, it gets primed to focus on those topics instead of finding genuinely novel gaps.

**The Judge** scores every candidate (from both the omissions manifest and the adversary's findings) across nine dimensions: extraction value, uniqueness, pattern contribution, contradiction depth, source reliability, relationship richness, temporal coverage, emotional diversity, and network density. All normalised to 0-1, unweighted mean composite. Above 0.55 is INCLUDE. The scoring makes decisions traceable — you can argue about the numbers, not about whether something "feels important."

The Judge also sees a corpus coverage matrix showing which dimensions are thin across all biographies. If habituation is weak in four of five subjects, it boosts habituation-related content in the fifth.

## The pipeline hardening

Running the new corpora through the extraction pipeline revealed why previous biographies had needed multiple iteration passes. The pipeline scripts had no retry logic — a transient API rate limit permanently lost that passage's extraction. Failed LLM calls returned empty results silently, so a passage that errored on all five extraction steps looked identical to a passage with nothing to extract. Three of five LLM-calling scripts used a naive JSON parser that broke on multi-object responses.

We built a shared `llm_utils.py` with exponential backoff retry, robust depth-tracking JSON parsing, and per-passage success/failure reporting. Applied it to all ten LLM-calling scripts in the pipeline. Both new corpora — Atticus and Marcus — ran through the pipeline first time with no manual iteration. That's the real test of whether the pipeline improvements are working: a cold run on new material, no human intervention.

## What's next

The methodology is documented and the pipeline is hardened, but all five biographies were still written by a single author without the three-agent quality loop. The next session runs the proper Author-Adversary-Judge cycle on each subject, addresses the SHOULD ADD items from the adversarial review, and re-extracts. That's when we find out whether the process actually produces richer engrams than the ad-hoc approach it replaces.

The goal dedup numbers will tell part of the story — fewer raw goals from better-written source material. But the real measure is dimensional coverage: does the engram have thick material across all 15 cognitive richness dimensions, or does it still have the same blind spots the single author always produces?
