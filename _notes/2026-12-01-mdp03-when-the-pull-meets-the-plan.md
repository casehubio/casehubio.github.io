---
layout: post
title: "When the Pull Meets the Plan"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, habits, goals, implementation-intentions, behavioral-synthesis]
---

# When the Pull Meets the Plan

Yesterday we landed the habit system — situation-fingerprinted reliability scores that modulate how automatic crystallised responses feel in the prompt. "Without thinking, you withdraw." That's the character's habitual response firing, and the LLM-as-deliberation-system gets to decide what to do about it.

Today's question: what happens when the character has explicitly decided to override a habit?

Adriaanse et al. (2011) call these *implementation intentions* — pre-committed if-then plans of the form "if situation X, then do Y instead of Z." They're not vague goals ("be more assertive"). They're specific cue-response overrides that name the triggering situation, the habitual response to suppress, and the replacement. The psychology is clear on why they work: the same cue that fires the habit also fires the intention, creating competing response activations at the moment of triggering. The character experiences tension, not substitution.

That tension is what I wanted to capture in the prompt.

## The Design Choice That Matters

The habit system is intentionally outcome-insensitive — habits persist after goal changes, value changes, or outcome devaluation (Wood & Rünger 2016). That's what makes them habits. Implementation intentions don't change this. They work *alongside* habits, not by modifying them. The habit still fires. The intention provides a competing response.

This meant the right integration point was BehavioralPromptSection's habit rendering path — not the CAPS engine, not the consolidation pipeline, not the goal system. When a habit fires with reliability above the pull-band threshold, we check for active GOAL nodes that carry intention properties matching the habit. If found, the override framing replaces the habit framing:

- **Automatic band** (reliability ≥ 0.7): *"You feel a strong automatic pull to withdraw, but you've committed to address the concern directly — it takes effort."*
- **Pull-toward band** (0.3–0.7): *"You feel the pull to withdraw, but your commitment to address the concern directly kicks in."*

The grading reflects that overriding a deeply ingrained habit requires more effort than overriding a moderate pull. The LLM decides whether the override succeeds — the prompt describes the tension, not the outcome.

![Intention override in the habit rendering path](images/2026-12-01-intention-override-flow.svg)

## Two Formation Paths

Implementation intentions form through two paths:

**Explicit properties** on GOAL nodes — `intention-trigger` names the CAPS input that fires the habit, `intention-suppress` names the CAPS output to override, `intention-replace` describes the replacement behaviour. MindMapExtractor can populate these from conversation ("when someone criticises me, I want to respond constructively instead of shutting down").

**Graph-derived** via `blocks` edges — when a GOAL node has a `blocks` edge to a BEHAVIORAL node, we infer the intention automatically. The goal's name becomes the replacement text. This captures the organic case where the goal system already knows a goal conflicts with a habitual response.

Explicit properties take precedence when both paths produce a match. The rationale: if someone has taken the time to spell out "if X, then Y instead of Z," that specificity should win over a structurally inferred intention.

## What It Doesn't Do

No new SPIs. No new modules. No new node types. The entire change is ~90 lines of production code in `BehavioralPromptSection` — three utility methods, a record, and an insertion into the existing habit rendering loop. Eight new tests bring the section's coverage to 35.

I deliberately avoided building an `IntentionSource` SPI. There's one consumer and one source right now. If the desiredstate planner needs to generate intentions later, extracting the SPI is a 30-minute refactor. Building it now would mean maintaining an interface with a single implementation for no concrete benefit.

The longitudinal test coverage (full consolidation → tick → prompt pipeline) is filed as a follow-up (#1275). The unit tests validate the rendering logic comprehensively, but they bypass consolidation — the end-to-end pipeline path needs its own scenarios.

## The Interesting Bit

What I find compelling about this addition is how small it is relative to what it enables. The habit system does the heavy lifting — situation fingerprints, reliability computation, arousal gating, competition groups. Implementation intentions are a ~90 line extension that creates a qualitatively different character experience: a character that not only has automatic behavioural responses but can actively struggle against them.

A character who has resolved to "address criticism directly" but whose body still pulls toward withdrawal — that's a character whose internal life has texture. The prompt doesn't say "you successfully override your habit." It says "you feel the pull, but your commitment kicks in." The LLM fills in whether the commitment holds or whether the habit wins this round.
