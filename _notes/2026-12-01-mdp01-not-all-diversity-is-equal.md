---
layout: post
title: "Not All Diversity Is Equal"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [diversity, trust, evenness, ecology, agent-selection]
---

# Not All Diversity Is Equal

The actor type diversity signal had a blind spot. An agent whose trust evidence came from 50 AI attestors and a single human got the same diversity bonus as one with 25 AI and 25 human. Both had `{HUMAN, AGENT}` in their type set — two types present — so the selector treated them identically.

This is richness without evenness. Ecology figured this out decades ago: a forest with 999 oak trees and 1 pine is not diverse in the same way as a forest with 500 of each. The count of distinct species tells you something, but the distribution tells you more.

## The Metric That Fits

I needed a [0,1] scalar that answers "how balanced are these counts?" without being sensitive to how many categories exist. That second property — richness-independence — matters because `ActorType` currently has three values (HUMAN, AGENT, SYSTEM) but will grow. A metric that shifts when you add a fourth type, even though the proportional split hasn't changed, is a metric that breaks on API evolution.

Claude ran a literature survey across the ecology and information theory canon. Smith & Wilson's 1996 paper "A consumer's guide to evenness indices" was the key find — they established richness-independence as the critical criterion and showed that most commonly used indices fail it. Pielou's J (normalized Shannon entropy), the most cited evenness measure, fails. Simpson's E fails. Only a handful pass.

Bulla O (Bulla 1994) won on three counts: it passes richness-independence, it discriminates strongly between balanced and imbalanced distributions, and it's five lines of code with no logarithms.

The formula: sum `min(pᵢ, 1/S)` across all types, then normalize to [0,1]. Intuitively, it measures how much of the distribution falls within the "fair share" band — if every type has at most its proportional share, evenness is 1.0. If one type dominates, the sum is barely above the floor.

Concrete values for our scenarios:

| Distribution | Evenness |
|---|---|
| 25 AGENT + 25 HUMAN | 1.00 |
| 50 AGENT + 1 HUMAN | 0.04 |
| 40 AGENT + 5 HUMAN + 5 SYSTEM | 0.30 |
| 17 AGENT + 17 HUMAN + 16 SYSTEM | 0.98 |

That 0.04 for the 50:1 case is the point. A token minority attestor — one human among fifty AI agents — no longer earns the full bonus.

## What Changed

![Before and after bonus computation](images/actor-type-evenness-before-after.svg)

The assessment record's `Set<ActorType>` became `Map<ActorType, Integer>` — per-type counts instead of just presence. The assessor already iterates every snapshot to extract actor types; changing `add()` to `merge(type, 1, Integer::sum)` was a one-line diff.

`actorTypeEvenness()` on the assessment record computes Bulla O from those counts. The selector multiplies: `actorTypeDelta × pairWeight × evenness`. The pair weights (HUMAN+AGENT = 1.0, HUMAN+SYSTEM = 0.7, AGENT+SYSTEM = 0.3) stay — they capture which combination of types is most valuable. Evenness captures how real that combination is.

The `actorTypeDelta` default stays at 0.02. The ceiling is unchanged — a balanced distribution still earns the full bonus. What tightens is the floor. A 50:1 imbalance now yields 0.02 × 1.0 × 0.04 = 0.0008 instead of the full 0.02.

## Why Bulla, Not Shannon

The tempting choice was normalized Shannon entropy (Pielou's J) — it's everywhere in the literature, well understood, and what most people reach for first. I nearly went with it.

The problem is that Pielou's J is not independent of richness. Add a new `ActorType` value tomorrow, and J shifts for every existing distribution, even if the proportional split is identical. Bulla O doesn't. When the type space grows from 3 to 6, existing assessments keep their meaning. For a field on a versioned API record, that stability matters.

The trade-off: Bulla O values run lower than Pielou J for the same distribution (80:20 gives Bulla 0.40 vs Pielou 0.72). That's correct — Pielou systematically overestimates evenness. But it means the effective actor type bonus is smaller on average than the old binary approach. A 70:30 split gets Bulla 0.60, not Pielou's 0.88. That feels right — 70:30 isn't very diverse.

One to watch: if the type space does expand significantly, the first few assessments after adding new types will naturally start with low counts for the new type, suppressing evenness temporarily until the evidence base catches up. That's arguably correct behaviour — you shouldn't get credit for diversity you haven't demonstrated yet — but worth monitoring.
