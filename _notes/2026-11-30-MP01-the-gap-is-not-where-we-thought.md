---
layout: post
title: "The Gap Is Not Where We Thought"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, accuracy, calibration, replay-validation]
---

# The Gap Is Not Where We Thought

We ran the EmulatedGame accuracy baseline against seven tournament datasets — HSC XXVII through XXVIII, DreamHack Dallas, Esports World Cup, FEL Cracow — spanning patches 4.1 through 5.0.14 and covering three years of professional play. The question was straightforward: how well does the EM predict what actually happens in real SC2 games?

The answer split cleanly in two depending on how you feed it.

## Two paths, same engine

The EM has two input modes. Tracker-driven mode gets every production event from the replay's tracker stream — ground truth, 100% coverage. CmdEvent mode reconstructs intents from the player's command stream, which Blizzard's replay format captures incompletely. Both modes run the same physics: the same movement model, the same production queues, the same collision resolution.

Tracker-driven accuracy across all seven datasets: approximately 100% for units, 100% for buildings, 90–100% for upgrades. No cross-patch regressions detected between 2018 and 2026 replays. The physics engine is sound.

CmdEvent accuracy at the five-minute checkpoint: 50–70% for units, 15–40% for buildings. The same physics, drastically different results.

![Two paths through the EmulatedGame — same physics, different input coverage](images/tournament-accuracy-cascade.svg)

## The cascade

The building deficit is the root cause, not the unit deficit. CmdEvent extraction captures roughly 43% of production commands from Blizzard replays — a known limitation of the replay format. When a Pylon command is missed, the EM never builds the Pylon. When the Pylon doesn't exist, the Gateway that would have been powered by it can't warp in units. When the Gateway doesn't exist, the Stalkers and Adepts that would have trained from it never appear.

The numbers at five minutes across all datasets combined:

| Category | GT | EM | Accuracy |
|---|---|---|---|
| Probe | 4195 | 2292 | 54.6% |
| SCV | 2433 | 1141 | 46.9% |
| Pylon | 471 | 131 | 27.8% |
| Assimilator/Refinery | 473 | 79 | 16.7% |
| Barracks | 195 | 29 | 14.9% |
| Orbital Command | 139 | 0 | 0.0% |

Workers dominate the absolute gap because they're the most numerous unit type, but the percentage gap is worst in buildings — particularly gas buildings and Terran production structures. Orbital Command at 0% is especially telling: the CC→OC morph command isn't being captured at all in the CmdEvent path.

## What this means for calibration

We've been chasing physics accuracy for months — mineral delivery timing, collision models, acceleration curves. All of that work was justified, and the tracker-driven results prove it landed. But the remaining gap in real-game accuracy isn't a physics problem. It's an input problem.

The fix path is now clear: improve CmdEvent extraction coverage for building commands, gas buildings, and Terran morphs. Each percentage point of building coverage gained cascades upward through units and economy. The physics engine is ready for it — when it gets the right inputs, it produces the right outputs.
