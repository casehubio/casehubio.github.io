---
layout: post
title: "Every Arrival Has an Answer"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, sc2-physics, mining, worker-retargeting, testing]
series: issue-840-initial-assignment-distribution
---

# Every Arrival Has an Answer

*Follows [Twenty-Five Loops](2026-12-13-mdp01-twenty-five-loops.md).*

The last entry ended with thousands of recorded decisions and no way to check the emulator against them. That's fixed now. Every arrival in every recording runs through the same decision function the emulator uses, and the answer is compared to what SC2 did.

## The crowded dock

One thing I hadn't measured was what happens when a worker arrives and two or more are already there. The one-worker rule has the 25-loop threshold, the acceptable-patch gate, the whole machinery. Does the same threshold apply at a crowded dock?

No. I went through every recording — 194 arrivals with two or more at dock, across all 337 files. The arrival leaves in 189 out of 191 cases where at least one worker was there before that loop. Sixty of those leaves have the harvester at 24 or fewer loops remaining, right where the one-worker rule would stay. The 25-loop countdown is irrelevant when the dock is crowded.

The two stays are both explained. One has no patch worth going to — every other dock is either claimed by a worker already walking there or holds a miner with more than 24 loops left. The other is a same-loop pair at a one-occupant dock, where sequential processing handles it naturally: the first worker evaluates the one-occupant rule and stays, becoming the second occupant; the second worker sees two and leaves.

## Replaying 3,557 decisions

The test reads all 337 recording files and reconstructs the dock state on every arrival loop: who is at each patch's dock, how many loops the miner has left, whether a retargeted worker is claiming the patch, whether it was mined recently. That state goes into `evaluateArrival`, the same static method `stepOneMineralLoop` calls during a game. The SC2 outcome — did the order target change on the next loop, and to which patch — is the expected answer.

![ArrivalDecisionTest replays each arrival through evaluateArrival and compares](images/2026-12-13-arrival-replay-architecture.svg)

At one occupant with 26 or more loops remaining, the emulator agrees with SC2 on 2,802 out of 2,804 arrivals. At 24 or fewer, 437 of 448 agree. The eleven disagreements are SC2's "three workers on this patch, some patch has none" override — a real rule, but one that needs reliable per-patch worker counts the test can't yet provide from the recordings.

The pick — which patch it goes to — agrees on 1,780 of 2,802 leaves. The 1,022 disagreements are almost entirely from blocked lines of sight, where SC2 uses an internal map of walkable space that changes during a game. We measured that effect with pylons and it's not computable from outside the engine. The emulator uses `floor(distance) + 1` and accepts the gap.

## The cascade

I tried wiring in the "always leave at two or more" rule directly. At two workers per patch, everything was fine. At four and a half, walk distance went from 3.68 to 12.74 — workers bouncing between docks endlessly because every dock had a waiting worker, every dock triggered the rule, and no dock was less busy than any other.

The fix is straightforward: only leave if a less-busy patch exists. That's what SC2 does (189 of 189 leaves go to a patch with fewer total workers; zero go to one with more). But in the emulator's simulation, `MAX_MINERS` is one, the queueing dynamics don't match SC2's, and counting waiting workers inflates the dock count at high saturation. The rule stays in `evaluateArrival` where the test validates it, but `buildPatchInfos` counts only the active miner until real walk baselines at high saturation can confirm the behaviour.

The test is the bridge. The SC2 rules are measured and validated per arrival. The emulator delegates its stay-or-leave decision to the same function the test checks, keeping them in sync as the queueing model improves.ye
