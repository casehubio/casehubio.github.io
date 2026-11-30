---
layout: post
title: "Splitting the Monolith That Wasn't Supposed to Be One"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [architecture, sc2data, physics, balance-data, config]
---

SC2Data started as a convenient place to put SC2 constants. Train times went in. Then build times, costs, HP, shields, speeds. Then MULE lifetime, Chrono Boost duration, energy regen rates. Then upgrade times. Then combat stats. Then unit attributes, sight ranges, defenses. Fourteen hundred lines later, it was a monolith — every Blizzard balance value and every calibrated simulation constant in one file, all hardcoded, with no way to vary anything between SC2 patches without recompiling.

The trigger wasn't the size. It was a drift bug. `WorkerPhysicsConfig` held 18 constants with one set of defaults. `WorkerPhysicsConfigProducer` held the same 18 as CDI `@ConfigProperty` annotations with *different* defaults. Gas harvest duration: 32.0 in the record, 31.7 in the producer. Gas approach docking: 0 in the record, 11.5 in the producer. The Quarkus application was running different physics from the unit tests, silently.

![SC2Data split architecture](images/sc2data-split-architecture.svg)

The fix was two refactorings that separated concerns that should never have been mixed.

## PhysicsConfig — what we calibrate

Worker simulation physics are empirical. Mining duration, gas harvest timing, steering force constants, acceleration, collision radii — these come from profiling real SC2 with per-loop instrumentation, not from Blizzard's data editor. They don't change between SC2 patches. I moved them into a SmallRye `@ConfigMapping` interface: 4 nested sections (Gas, Minerals, Worker, Steering), `@WithDefault` annotations as the single source of truth, `application.properties` for overrides.

The dual-default problem disappears. `PhysicsConfigLoader.load()` reads the same `@WithDefault` values in unit tests that Quarkus CDI reads at startup. One path, one set of values.

## BalanceData — what Blizzard decides

Train times, unit costs, HP, shields, upgrade durations, combat stats — these are Blizzard data-editor values. MULE lifetime was changed in patch 4.7.1. Chrono Boost was reworked multiple times. These need per-patch variation for accurate replay validation across different SC2 versions.

I ported the sparse overlay pattern from an earlier design that never landed: `EnumMap` per category, `getOrDefault` fallback to SC2Data, per-patch JSON delta files chained by build number. A baseline JSON is generated programmatically from current SC2Data — guaranteeing the baseline matches the code. Patch delta files contain only changed values. Version resolution maps SC2 `baseBuild` integers to the correct patch chain.

Nineteen categories now: the original ten (train times, build times, costs, HP, shields, speeds), plus upgrade times and costs, combat stats with nested bonus damage, unit defenses, unit attributes as enum sets, sight ranges, building gas costs, and economy lifecycle (the MULE/Chrono/Energy/Larva constants that moved out of PhysicsConfig).

```java
public int trainTimeInLoops(UnitType type) {
    return trainTimes.getOrDefault(type, SC2Data.trainTimeInLoops(type));
}
```

Every accessor follows this pattern. If the JSON has a value, use it. If not, fall back to SC2Data. SC2Data itself is unchanged — it remains the ultimate fallback, the values of last resort.

## What this opens up

The obvious win: multi-patch replay validation. A replay from patch 5.0.11 (Tempest speed nerf) gets different balance values than one from 5.0.16, without changing any Java code. But the less obvious win is that combat stats — currently mostly placeholder values (`(5, 2, 3.0f)` for most units) — can now be calibrated and updated in JSON without touching the code. The gap is documented in the data, not hidden in a constant nobody questions.

Production consumers don't read from BalanceData yet — that wiring is the next step. The data layer is built and tested; connecting it to EmulatedGame and the race models is follow-up work.
