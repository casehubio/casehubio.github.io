---
layout: post
title: "How StarCraft II Really Moves: Reverse-Engineering the Physics from Raw Positions"
date: 2026-12-22
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2, physics, fixed-point, movement, reverse-engineering, openbw]
series: issue-882-full-sc2fixed-migration
---

# How StarCraft II Really Moves: Reverse-Engineering the Physics from Raw Positions

StarCraft II runs every unit's movement through a fixed-point physics engine that Blizzard never documented. The [s2client-proto](https://github.com/Blizzard/s2client-proto) confirms the simulation is "completely deterministic when using the same random seed" and positions are "representable as a positive fixed point number," but that's where the official documentation ends. Everything else has to be extracted from the game itself.

I'm building an emulator ([QuarkMind](https://github.com/casehubio/quarkmind)) that replicates SC2's economy at the per-loop level — not approximations, not statistical models, but exact fixed-point matches against the real engine. The goal is an AI training platform that runs at millions of times game speed while producing identical results to the real game. Today I cracked the speed model, and the story of how is worth telling, because the bug was invisible for months.

## The Speed Model Was Wrong by One

SC2 uses Q19.12 signed 32-bit fixed-point arithmetic — 20-bit signed integer, 12-bit fraction, resolution of 1/4096. [walnut356](https://walnut356.github.io/posts/simulating-starcraft-p1/) independently confirmed this representation. Every position, velocity, radius, and angle in the engine uses it.

The emulator computed acceleration per game loop as:

```java
int accelStep = SC2Fixed.div(fromString("4.9"), fromString("22.4"));  // = 895
int perLoop   = SC2Fixed.mul(accelStep, DT_FP);                       // = mul(895, 182) = 39
```

The true value is 40.

![Double truncation diagram](images/2026-12-22-double-truncation.svg)

Each `mul` operation floors the result. The first division truncates 4.9/22.4 from 895.76 to 895. The second multiplication truncates 895×182/4096 from 39.77 to 39. Total loss: 0.77 fp per loop. Over a 25-step walk, that's ~20 fp of cumulative error — enough to arrive one full step early and produce a 104-loop cycle instead of SC2's 105.

The [SC2 Math blog](https://sc2math.wordpress.com) has had the answer since 2010: "constant ±40fp/tick accel/decel." I'd read it. I'd cited it. But I'd been computing the per-loop value from per-second constants through two truncation steps, and 39 was close enough to 40 that I never questioned it. The difference is invisible at any single step — it only shows up in the cumulative.

## The Recording That Broke It Open

I'd been stuck on the direction decomposition method for weeks. At the standard ~85° heading (probe walking from Nexus toward the nearest mineral patch), all direction methods produce nearly identical results because sin(85°) ≈ 0.997 — there's no room for quantization to discriminate between approaches.

![Multi-heading discrimination](images/2026-12-22-multi-heading-discrimination.svg)

Claude suggested recording at additional headings. The TorchesAIE map has 8 mineral patches at different angles from the base, so I added per-patch recorder tests and ran SC2.

The 0° recording — a probe walking exactly horizontal — produced this:

![Speed proof from axis-aligned recording](images/2026-12-22-speed-proof.svg)

X-deltas during acceleration: 80, 120, 160, 200, 240, 280, 320, 360, 400, 440, 480, 520, 560, 600, 640. Every single value is a clean multiple of 40. Not 39 — 40. The speed model was wrong, and the axis-aligned heading proved it by removing direction decomposition entirely. At 0°, the direction component is essentially 1.0, so displacement equals speed directly.

The old emulator would have produced 78, 117, 156, 195, ... — consistently 1-3 fp short. That error compounds.

## What BW Tells Us About SC2

SC2's movement system descends from Brood War's. I read through the [OpenBW](https://github.com/OpenBW/openbw) source code — a clean-room BW reimplementation — to understand the ancestor.

![BW movement architecture](images/2026-12-22-bw-movement-architecture.svg)

BW's movement works like this per game frame:

1. **Direction is a 256-entry lookup table.** The angle from unit to target is quantized to one of 256 directions. Each entry has pre-computed (cos, sin) in fp8 (8 fractional bits). Once set, the direction stays fixed until the unit needs to turn.

2. **Velocity = direction × speed.** Not `direction × speed × dt` — the speed IS the per-frame displacement. BW uses `(dir.raw × speed.raw) >> 8`, with arithmetic right shift (floor toward negative infinity).

3. **DDA position accumulation.** `exact_position += velocity` each frame, tracked in fp8. The visible position is `integer_part(exact_position)`, extracted by right-shifting. The sub-integer precision carries between frames — classic DDA behavior. This means the per-frame visible delta is NOT simply the truncated velocity — it's the change in the truncated cumulative, which produces different rounding patterns.

4. **Octagonal distance.** BW uses `xy_length` for distance calculations — not euclidean. When `min < max/4`, it returns `max` (Chebyshev). Otherwise it applies a weighted octagonal formula: `max - max/16 + min*3/8 - max/64 + min*3/256`.

5. **Snap to waypoint** when `currentSpeed >= remainingDistance`.

SC2 adapted this to Q19.12 precision, but the fundamental architecture is the same.

## What We Now Know

The direction method is D: `displacement = mul(div(component, distance), speed)`. This was confirmed from the multi-heading recordings:

- **At 0°:** dir_x matches 4096 (exact unity) for all 24 steps
- **At 42°:** dir_x = 2970 matches 15+ acceleration steps
- **The F method** (`mul(component, div(speed, distance))`) only matches 2-3 steps at any heading

| Fact | Value | Evidence |
|------|-------|----------|
| Accel per loop | 40 fp | SC2 Math blog; 0° recording |
| Max speed per loop | 720 fp | 3.9375 u/s / 22.4 loops/s × 4096 |
| Preserved speed after deposit | 40 fp | First delta at 0° = 80 = 2 × 40 |
| Halt distance | Σ decel speeds | halt_dist(720) = 6120; SC2 Math confirms |
| Direction method | D: mul(dir, speed) | 0° and 42° recordings |

## What We Don't Know Yet

The distance formula SC2 uses for direction normalization isn't euclidean. At 42°, the confirmed dir_x = 2970 requires a distance of approximately 13,710 — about 2% more than the euclidean distance of 13,436. No standard approximation (alpha-max-beta-min, BW's octagonal `xy_length`, full-precision euclidean) produces this value.

The minor-axis component also can't be explained by per-step `mul(dir, speed)` — it requires some form of sub-FP accumulation across loops, consistent with BW's DDA pattern but adapted to Q19.12.

Both of these are solvable with more heading data. The 0° recording proved the speed model. The 42° recording narrowed the direction method. Five more patch headings are ready to record — each one adds constraints on the distance formula.

## Why This Matters Beyond SC2

SC2 is one of the most complex real-time strategy games ever made — hundreds of unit types, multi-scale decision-making from economy through micro, and a continuous real-time action space that pushes both planning horizon and tactical depth. It's arguably the most demanding AI testbed available, and [AlphaStar](https://www.nature.com/articles/s41586-019-1724-z) proved it can support world-class AI agents.

An exact emulator makes this testbed programmable. Millions of simulated games per hour instead of real-time SC2 runs. Deterministic, reproducible training environments. The ability to test counter-factuals, adjust rules, isolate tactical scenarios. Getting the physics right down to the last fixed-point bit is what makes the gap between emulated and real SC2 close to zero — so tactics learned in simulation actually transfer.
