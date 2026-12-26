---
layout: post
title: "When Markets Have Memory"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/fsitrading]
tags: [drools, cep, ras, temporal-detection, market-patterns]
---

# When Markets Have Memory

A flash crash isn't a single event. It's a price drop that accelerates while volume spikes — two signals that only mean something together, within a time window. The previous detection code couldn't see this. Each ganglion fired on a single event match: "is the market condition VOLATILE?" Yes or no, one event at a time, no memory of what came before.

Drools CEP changes that. Stream-mode sessions hold facts across events, sliding windows accumulate state, and pseudo clocks let tests advance time deterministically. The `casehub-ras-drools` module wraps all of this in `DroolsGanglion` — a `Ganglion` implementation that compiles DRL rules at construction time and maintains long-lived sessions per situation.

## Five Patterns, Five DRL Files

Each temporal pattern that matters for overnight risk management gets its own rule file:

| Pattern | What it detects | Key Drools feature |
|---------|----------------|-------------------|
| **Flash crash** | Price drops >5% from window high + volume >3× average within 10 minutes | `accumulate` with `max()` over `window:time(10m)` |
| **Liquidity gap** | Spread exceeds threshold for 3+ readings within 5 minutes | `accumulate` with `min()` — checks ALL readings are wide, not just the average |
| **Sustained selling** | Volume >2× average for 5+ readings within 15 minutes | `accumulate` counting high-ratio events |
| **Correlated moves** | 3+ instruments in the same sector drop >3% within 30 minutes | Two-rule design — subsidiary rule inserts `PriceDropFlag` events, main rule uses `collectSet` for distinct instruments |
| **Overnight gap** | First price at market open differs from last close by >2% | `this after` temporal operator between CLOSE and OPEN facts, with `@expires(36h)` to prevent unbounded retention |

The correlated-moves rule is the most interesting. Drools' `count()` can't deduplicate by instrument — it counts total facts, not distinct values. The fix is a two-rule cascade: a subsidiary rule detects per-instrument drops and inserts `PriceDropFlag` event facts, then the main rule accumulates distinct instruments using `collectSet`. The `PriceDropFlag` facts need `@role(event)` and `@expires(30m)` — without temporal expiry, they persist forever in the long-lived session and the 30-minute window constraint silently breaks.

![Market event detection flow through Drools CEP to situation triggering and meta-situation composition](images/drools-cep-detection-flow.svg)

## The Meta-Situation Problem

A flash crash on its own triggers monitoring. A flash crash while risk limits are near breach triggers escalation to the on-call trader. These compound detections are meta-situations — situations composed from other situations.

The platform provides `SituationWatcherGanglion` for exactly this. It listens to `ras.situation.triggered` events and maps them to detection signals. Put two watchers in a `ChainMode.And`, and the meta-situation fires when both child situations trigger within a correlation window.

Except it doesn't work. `SituationWatcherGanglion` has no concept of *which* situation produced the event. Both watchers in an AND chain have identical `changeTypeMapping` — `triggered → DETECTED` — so a single situation trigger event satisfies both sides simultaneously. The AND becomes a tautology.

The workaround: expression-rules ganglions with lambda filters that check the `situationid` CloudEvent extension. Each watcher fires only when the specific situation it's watching for produces the event. It works, but it's a workaround — the real fix is adding `watchedSituationId` to the platform API.

## What Didn't Happen

The original plan included migrating the Java situation provider to YAML. `YamlSituationDefinitionProvider` supports `expression-rules`, `naive-bayes`, and `situation-watcher` ganglion types with templates, parameter substitution, and deep merge overrides. It would have been cleaner.

But `YamlSituationDefinitionProvider` lives in the `casehub-ras` runtime jar. The `ras-runtime-not-dependency` protocol exists because that jar brings CDI beans — `InMemoryOutcomeLedger`, `MissedDetectionRecorder` — that cause unsatisfied dependency errors when `SituationStore` isn't on the classpath. Adding the runtime to get the YAML parser would violate the protocol and introduce the exact CDI conflicts it was written to prevent.

The YAML migration is deferred until the parser is extracted into its own module. Three upstream issues filed — the parser extraction, a `type: drools` ganglion type for YAML, and the `watchedSituationId` filter. Each removes one reason the Java provider needs to exist.

## Executable Model Gotchas

Drools' executable model compiler (`ExecutableModelProject`) generates Java code from DRL. Two type-erasure issues surfaced during implementation:

The `max()` accumulate function returns `java.lang.Number`, not `double`. The generated lambda receives it as `Object`. Arithmetic like `$high - $curPrice` fails at compile time because Java can't subtract a `double` from an `Object`. The fix: explicit casts — `((Number) $high).doubleValue()` in `eval()` blocks.

Same issue with `collectSet()` — returns a raw `Set` that the executable model sees as `Object`. `.size()` doesn't compile. Cast to `java.util.Set` in the eval.

Both are well-known Drools issues with the executable model's type inference, but they don't surface until you use accumulate functions with stream-mode CEP — the combination of temporal windows and type-erased results is where the generated code breaks.

The fact records also need `long` timestamps, not `java.time.Instant`. Drools CEP's `@timestamp` annotation extracts a `long` for the pseudo clock — it can't convert from `Instant`. The extractor does the `toEpochMilli()` conversion at extraction time.
