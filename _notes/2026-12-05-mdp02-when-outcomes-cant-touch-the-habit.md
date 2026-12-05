---
layout: post
title: "When Outcomes Can't Touch the Habit"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, habits, cbr, outcome-learning, caps]
series: issue-1262-cbr-outcome-feedback
---

# When Outcomes Can't Touch the Habit

The habit system (#597) shipped with a hard constraint: habits are outcome-insensitive. The character who checks their phone at every red light doesn't stop because someone told them it's dangerous. They stop when they nearly rear-end someone and the experience rewrites the habitual response. This is Wood and Rünger (2016) — the defining property of habitual versus goal-directed behaviour.

But the CBR classification cache already records outcome quality for every situation the CAPS engine settles. `ClassificationOutcomeEvaluator` computes a success rate after each consolidation pass — convergence quality times attractor strength — and feeds it back to the cache via `recordOutcome`. The signal exists. Nothing reads it.

The question for #1262: how do you let outcome information reach the habit system without violating outcome-insensitivity?

## The spike that killed the obvious approach

The first instinct was EMA retention modulation — make the strength EMA converge slower when outcomes are bad. Higher retention, more inertia, slower formation. The formula is clean and the parameter is interpretable.

The spike showed it doesn't work. After 25 consolidation passes, the difference between perfect outcomes and terrible outcomes was 0.38%. The EMA converges to the same asymptote regardless of retention — retention only changes how fast you get there.

What you actually need is to modulate the asymptote itself. The fix: scale the boosted strength before it enters the EMA update.

```
outcomeModulation = cautionFloor + ema × (1 - cautionFloor)
modulatedStrength = boostedStrength × outcomeModulation
```

With `cautionFloor=0.5`, bad outcomes cap the asymptotic strength at half the normal value. After 15 passes: good outcomes converge to 0.9, bad outcomes to 0.45. That's a signal that matters.

## Two pathways, two brain mechanisms

The design arrived at two pathways, not because I wanted both but because each one alone leaves a gap.

![CBR outcome feedback pathways](images/cbr-outcome-feedback-pathways.svg)

**Formation speed** operates at consolidation time. `BehavioralSynthesisPhase` reads a `context-outcome-ema` property from the BEHAVIORAL node, scales the boosted strength by the outcome modulation, and writes the EMA update after the CBR outcome is recorded. One-pass delay — the current pass uses the stored EMA from previous passes. This is Pearce and Hall (1980): the learning rate itself is modulated by prediction error. When CAPS doesn't converge cleanly in a context, the system is slower to commit new responses to habit.

But formation speed alone leaves established habits untouched. A habit that formed during a good-outcome period persists at whatever strength it reached, even as outcomes deteriorate. The character continues on autopilot in a context where autopilot is failing.

**Arousal threshold** operates at render time. `BehavioralPromptSection` reads the same `context-outcome-ema` from matched habits and lowers the effective arousal onset in `HabitReliabilityComputer`. The habit itself doesn't change — the system just becomes more vigilant about overriding it with deliberation. This is the anterior cingulate conflict monitoring model from Botvinick (2001): sustained alertness in contexts where responses have been unreliable.

The combined effect is a smooth gradient. At moderate arousal (0.15 delta), a stable context renders in the automatic band (reliability 0.90), a mixed context in pull-toward (0.68), and a volatile context near the bottom of pull-toward (0.45). No discontinuities.

## What it preserves

Both pathways operate on `context-outcome-ema` — a per-dominant-input, per-agent EMA stored as a property on BEHAVIORAL nodes. The property is absent until outcome feedback is enabled, and absent means no modulation. Every existing test passes without change because `orElse(1.0)` is the default.

The feature ships disabled. `casehub.mindmap.consolidation.behavioral.outcome-feedback-enabled=false`. Fingerprints accumulate, attractors crystallise, habits render — all exactly as before. Enabling it activates both pathways through one toggle.

The outcome-insensitivity constraint holds. Formation speed modulates what goes INTO the EMA, not the stored value. The existing strength is preserved through EMA retention — only incoming reinforcement is discounted. And the arousal threshold doesn't touch strength at all; it shifts where the arousal gate activates. An established habit that stops being re-experienced retains its strength indefinitely.

What outcome feedback adds is caution where the evidence warrants it. The character still has the habitual response. It just forms slower in unstable contexts, and gets overridden more easily when things aren't going well.
