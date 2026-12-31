---
layout: post
title: "Closing the Governance Learning Loop"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, intent-normaliser, feedback-loop, session-reporting]
---

# Closing the Governance Learning Loop

The IntentNormaliser has been sitting in platform for weeks — a mechanical NLP engine that resolves natural language into structured intents. Qhorus governance already knew how to detect governance acts via corpus pattern matching. The question was never whether these two things should talk to each other. The question was what happens at the boundary.

Four issues covered the integration chain. I expected greenfield implementation. What I found instead was that most of the wiring already existed from earlier work — the extraction layer, the corpus bootstrap registration, even the feedback adapter. The real gaps were smaller and more interesting than the issues implied.

## The Guard That Wasn't

`GovernanceActDetector` runs three extraction layers: structured declarations from MCP tools, corpus pattern matching, and the IntentNormaliser. The first two checked `enabledLayers.contains()` before firing. The IntentNormaliser didn't — it ran whenever it was wired in, regardless of channel policy.

![Detection layer gating](images/2026-12-31-mdp04-detection-layer-gating.svg)

This matters because channel policy is how operators control which detection mechanisms are active. A channel configured for `CORPUS_MATCH` only shouldn't have the intent normaliser producing advisories. The fix was one line, but the inconsistency would have been invisible in production until someone configured a channel with specific layer restrictions and got unexpected governance advisories.

## Cross-Layer Mismatch Detection

The more interesting gap: when IntentNormaliser and corpus matching both resolve a governance act from the same message but disagree on what it is, nothing flagged the conflict. Structured-vs-corpus mismatch detection already existed. Intent-vs-corpus didn't.

The detector now compares the intent layer's resolved template against the corpus match. When they disagree on template name or namespace, a `governance:intent-corpus-mismatch` WARNING advisory fires with both interpretations and their confidence scores. This gives operators a signal that the mechanical and pattern-based tiers see the same text differently — worth investigating before the mechanical tier trains on it.

## The Feedback Loop

This is where it gets interesting. `GovernanceFeedbackAdapter` existed, fully tested, with a clean `confirmAct()` method that constructs an `IntentResolution.Resolved` and calls `IntentFeedback.confirm()`. Nothing in production called it.

![Governance feedback loop](images/2026-12-31-mdp04-governance-feedback-loop.svg)

The wiring point is in `GovernanceActDetector.detect()` itself. After all three layers run, if corpus or structured detection confirmed a governance act that the IntentNormaliser missed, the detector calls the feedback adapter. The confirmed phrasing enters the variation corpus. Next time the same phrasing arrives, the IntentNormaliser resolves it mechanically — no corpus matching needed.

The feedback fires only when the intent layer didn't already resolve the same act. If both agree, the mechanical tier already handles it; feeding back would be circular.

## Session Reporting

The last piece: when a single message triggers multiple governance acts, the detector reports the combination to `IntentSessionReporter`. This feeds the composition promotion pipeline — recurring compound patterns can be promoted to first-class compound intents. A message that consistently triggers both "assignment" and "deadline" might become a compound "assignment-with-deadline" intent.

A code review caught that this needed deduplication. When corpus and IntentNormaliser both resolve the same act, the advisory list contains two entries for the same template. Without dedup, the session reporter would see two steps and incorrectly report a multi-act session. The fix collects by `namespace:name` before checking the threshold.

## What This Opens Up

The mechanical tier now grows its own coverage. Every governance act that corpus matching or structured declarations confirm teaches the IntentNormaliser a new phrasing. Over time, more detections shift from the pattern-matching tier to the mechanical tier — faster, more consistent, and with confidence scores instead of binary match/no-match. The session reporting means compound governance patterns get surfaced automatically rather than requiring someone to notice them and register them by hand.

The next issue in the queue — notification infrastructure migration — is a topic change. The IntentNormaliser chain is complete.
