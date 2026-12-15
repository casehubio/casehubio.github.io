---
layout: post
title: "Per-Principal Calibration and Trust Decay"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [calibration, confidence, trust-decay, band-adjustment, intent-normaliser]
---

# Per-Principal Calibration and Trust Decay

The confidence pipeline already adjusts thresholds based on observed precision — if AUTO_EXECUTE intents keep getting confirmed as correct, the threshold stays low. If they're frequently wrong, it tightens. But until now, those thresholds were per-namespace. Every user in the same namespace got the same confidence bands, regardless of their individual track record.

That's wrong in practice. A power user who correctly confirms every intent should earn a looser trigger than someone whose confirmations are mixed. The namespace default is a reasonable starting point, but individual users diverge from it fast.

## The Principal Overlay

The fix extends `CalibrationStore` with principal-scoped overloads — `current(namespace, principalId)` and `recordOutcome(namespace, principalId, band, correct)`. Both are default methods that fall back to namespace-level behaviour, so every existing implementation inherits backward compatibility without changes.

The interesting design question was where to apply the per-principal thresholds. `TemplateBackedIntentNormaliser` calls `calibrationStore.current(namespace)` today and uses those thresholds to score confidence. Threading a `principalId` through `IntentNormaliser.resolve()` would mean changing a `@FunctionalInterface` SPI that shouldn't know about principals.

Instead, the re-scoring happens in `ReflexEvaluator` — which already has the principalId and already applies per-principal band adjustment. It fetches the per-principal `CalibrationState`, then calls `ConfidenceScore.of(score, perPrincipalAutoThreshold, perPrincipalConfirmThreshold)` to re-derive the band before passing it to `BandAdjuster`. The normaliser stays principal-unaware. The evaluator is where principal concerns converge.

![Per-principal confidence pipeline](images/2026-12-13-per-principal-calibration.svg)

The storage layer mirrors the pattern. `CalibrationCounterStore` gets the same principal-scoped overloads, and `FileBackedCalibrationCounterStore` writes principal counters to a separate YAML file (`calibration-counters-principals.yaml`), keyed by `namespace/principalId`. Namespace and principal counters are fully isolated — recording a per-principal outcome never touches the namespace aggregates.

## Trust Decay

A second problem sits alongside calibration: once a user earns AUTO_EXECUTE on an intent, that promotion persists indefinitely. Six months later, their usage patterns may have changed completely, but the system still auto-executes without confirmation.

Trust decay addresses this by checking the most recent decision timestamp inside `ConfirmationBasedBandAdjuster.adjust()`. If the last activity for a principal+intent+namespace combination is older than the configured `inactivityDays` (default 30), the band regresses one level: AUTO_EXECUTE drops to CONFIRM. CONFIRM never drops to ESCALATE — the system asks once, it doesn't panic.

```java
if (config.inactivityDays() > 0) {
    Instant cutoff = clock.instant().minus(Duration.ofDays(config.inactivityDays()));
    if (mostRecent.timestamp().isBefore(cutoff)
            && baseBand == ConfidenceBand.AUTO_EXECUTE) {
        return ConfidenceBand.CONFIRM;
    }
}
```

This is lazy evaluation — decay is checked at the moment someone uses the intent again, not via a scheduled sweep. The next confirmation resets the timer and the user earns their way back through the normal promotion path.

`BandAdjustmentConfig` picks up the new `inactivityDays` field with a two-arg constructor that defaults to 30 days, so all existing call sites work unchanged.

The ordering matters: decay runs before the existing escalation and promotion logic. If a user has been inactive AND has stale rejections, the system asks for confirmation rather than escalating on old data. Stale signal is weak signal — asking is the right response, not escalating.
