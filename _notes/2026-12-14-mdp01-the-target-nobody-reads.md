---
layout: post
title: "The Target Nobody Reads"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulation, mining, reroute, calibration, sc2]
---

# The Target Nobody Reads

The EM's reroute code has been computing the right answer and throwing it away.

`evaluateArrival()` runs SC2's validated sort — empty dock, then not-recently-mined, then whole-number distance, then map-scan order — and returns a `targetPatchIndex`. The sort was proven against 829 controlled sweep arrivals. But the calling code on line 822 checks `decision.leave()`, discards `decision.targetPatchIndex()`, and runs its own nearest-patch search by raw distance. The SC2-matching target goes unused.

The nearest-distance selection creates a pinball effect. A worker bounces from one busy nearby patch to the next busy nearby patch, counting each bounce as a reroute. At 2.0 workers per patch on TorchesAIE, this produces 290 reroutes — a 36% switch rate — where SC2's actual rate is 12%. The average walk distance lands at 2.98u against SC2's 3.40u, a −12.4% gap. And patch p-2, sitting at the geometric centre of the mineral line, absorbs a third worker while p-3 stays at one: `[2,2,3,1,2,2,2,2]` instead of a balanced `[2,2,2,2,2,2,2,2]`.

![Reroute target selection: computed but discarded](images/2026-12-14-reroute-target-discarded.svg)

The obvious fix — wire `targetPatchIndex` into the reroute code — collapsed reroutes from 290 to 6. The distribution improved to `[2,2,2,2,2,2,2,2]` but the walk distance dropped to 2.85u, worse than before. Workers landed in stable positions on the first try and never switched again. SC2's 12% switch rate disappeared entirely.

The reason was sitting in `buildPatchInfos`, line 1182: `recentlyMined = false` and `claimed = false`, hardcoded. The EM never tracks which patches were mined in the last ~170 loops. With every patch reporting `notRecentlyMined = true`, the sort degenerates to `emptyDock > distance > mapScan`. Workers go to the closest empty dock, stay there, and the spreading force that drives SC2's 12% switch rate — avoiding recently-mined patches — never fires.

This also explained a puzzle in the test harness. `ArrivalDecisionTest` validated `evaluateArrival` against SC2 profiler recordings and showed 1,030 target-pick disagreements out of 2,810 — only 63% accuracy. I was ready to conclude the sort order was wrong. Claude ran a recording-type split and found 897 of the 1,030 disagreements came from sweep recordings. These are multi-trial files where the recorder teleports probes between trials — it captures observations during WALKING and ARRIVED states but not during FINISHING, so the test never sees carrying transitions and `lastHarv` stays at NaN for every patch. SC2 internally remembers which patches prior trials mined. The test doesn't.

The 829-of-829 controlled sweep validation — the one that proved the sort order — excluded these contaminated arrivals by design. `ArrivalDecisionTest` replays all of them without the exclusion filter, measuring the test harness's blind spot, not `evaluateArrival`'s accuracy.

That leaves 133 genuine non-sweep disagreements to investigate once `recentlyMined` and `claimed` are live. The sort order itself is vindicated. The fix is straightforward: track recently-mined state in `MineralPatch`, pass it accurately through `buildPatchInfos`, and let the validated sort do what it was built to do.
