---
entry_type: diary
subtype: technical-discovery
projects: casehubio/quarkmind
date: 2026-12-22
title: The Velocity That Steered Itself
---

# The Velocity That Steered Itself

We spent three weeks trying to match SC2's per-loop worker displacement at non-axis-aligned headings. Every model failed. The 42° recording showed 36 position deltas that no constant direction and no known displacement formula could reproduce. We proved mathematically that no single `dir_y` value satisfies all 18 acceleration steps — the ranges don't intersect.

The problem was the premise.

## What we assumed

Direction is computed once at trip start and cached. Speed is a scalar N×40. Displacement is `mul(dir, speed)`. The x-axis data at 42° supported this beautifully — `dir_x = 2970` appeared perfectly constant across all 18 steps. The y-axis refused to cooperate.

Six models, three headings, two external AI sessions, and a deep dive into OpenBW's source code. Every model had the same failure mode: the effective `dir_y` drifts from ~2714 at step 2 to ~2699 at step 17. No constant value satisfies both.

## What SC2 actually does

SC2 doesn't decompose speed into direction components. It carries a velocity vector:

```
speed = min(720, round(|v|) ± 40)
d     = unit(target - pos)
w     = unitBlend(16·d + 15·unit(v))
v     = trunc(w · speed / 4096)
pos  += v
```

The velocity IS the displacement. Each loop, the engine derives speed from the previous loop's truncated velocity magnitude, re-aims toward the target, blends 15/16 of the old heading with the new direction, and truncates the result. The truncation feeds back into the next loop's speed, which feeds back into the next loop's truncation.

This is a feedback loop, not a lookup table.

![Velocity-blend model](images/2026-12-22-velocity-blend.svg)

## Why `dir_x = 2970` looked constant

The apparent constancy at 42° was a coincidence of slope. Cosine changes slowly near 45° — a 0.1° heading shift moves the x-component by less than 1 fp, invisible at any speed we tested. Sine changes faster at the same angle, making the y-component visibly inconsistent. We were looking at the axis where the signal was weakest and concluding the direction was cached.

The real direction is ~3030 (Euclidean normalization toward patch centre). The apparent 2970 came from dividing observed displacement by overstated speed (N×40 instead of the actual round(|truncated_v|)+40, which at step 17 is 705, not 720).

## What broke the impasse

The breakthrough came from a cloud Claude session that couldn't see any of our prior work — only the pushed `main` branch and the data tables in a GitHub issue. Starting fresh, it tested the BW-style model (velocity as a vector, re-aimed each loop) and found 36/36 and 26/26 exact matches. No fitted parameters.

The 15/16 heading blend and the bias-7 rounding came from a follow-up analysis of 1,358 corner-turn ticks. The blend is well-supported (95.4% exact). The bias is empirical — no known mechanism, just the number that fits.

## Validation

Five front-row patch headings reproduce SC2's per-loop deltas at 94–100% (one-step scoring, both axes must match). Two of those — P2 at 17° and P1 at 0.3° — were blind validations, never seen by the model during development.

| Heading | Steps | Match |
|---------|-------|-------|
| 85.4° | 26 | 100% |
| 42.3° | 36 | 100% |
| 17.0° | 28 | 100% (blind) |
| 0.3° | 28 | 100% (blind) |
| -42.3° | 33 | 100% |
| -31.6° | 34 | 94% (2 misses ±1) |

Back-row patches (P3 and P6) don't match — they need waypoint fitting for the aim point, which is future work.

## What it changes

The emulator's cycle is currently 107 loops instead of SC2's 105. The +2 comes from using the existing 0.85-tile arrival circle instead of the outline-based braking that the velocity-blend model implies. That's the next step — outline braking, one commit at a time, return walk first (best supported), then outbound.

The old F+Dock decomposition (`frac = step/dist, move = comp × frac`) is disabled. It matched steps 1–3 from hardcoded positions but was fundamentally the wrong model. The 2.2% "direction truncation" explanation in the physics doc was a correct observation of the magnitude shortfall, but attributed to the wrong cause. The shortfall is from truncation feedback through velocity, not from direction decomposition.

## The lesson

When a model fits the major axis perfectly and fails the minor axis, the instinct is to fix the minor axis — try a different distance formula, a different rounding mode, a different accumulator. We tried all of those. The actual problem was that the model structure was wrong. The major axis fit was masking the error because one axis happened to be insensitive to the thing that was actually varying.

Fresh eyes, starting from the data without our accumulated assumptions, found the answer in a day.
