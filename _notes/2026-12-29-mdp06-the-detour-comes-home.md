---
layout: post
title: "The Detour Comes Home With You"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, emulation, economy]
---

# The Detour Comes Home With You

In StarCraft II, the longest walk from the nexus to one particular mineral patch is 3.29 tiles with 8 workers on the map and 3.55 with 36. It's the same patch and the same nexus, and the walk goes straight there, without being sent to another patch on the way.

The obvious guess is traffic. But mining workers in SC2 don't bump into each other, they walk straight through. So where does a quarter of a tile come from?

Claude and I went through the recordings and looked at where each of those long walks starts. There are nine of them, to two patches, and all nine have the same history: on the trip before, the worker had arrived at a taken patch and SC2 had sent it on to another one.

![One worker's recorded walks: out by way of a taken patch, home from the far side, straight out again, and its usual walk.](images/2026-12-29-the-detour-comes-home.svg)

Here is one of them. It walks up to a taken patch, gets sent on, and reaches its new patch from the outside, so it mines on the far side. None of the workers that came straight from the nexus stood there. That detour took 9.15 tiles instead of about 3.3, and we all know about that part.

Then it has to get home, and other patches are in the way. It goes back around them, 6.28 tiles, nearly twice its usual way home. That brings it to another spot at the nexus, and from there even the straight walk out is longer than usual, 3.55 tiles instead of 3.28. Only on the trip after that is it back to normal.

So one busy patch costs this worker three walks, and only the first of them looks like a detour.

It also tells me what not to build. A table with one walking time for each patch would be wrong here, however carefully we measured it, because the time depends on where the worker stood one trip earlier. The emulator has to carry that along, worker by worker. Ours does. But of the 5237 recorded walks where SC2 sent a worker on, 195 still come out wrong in it, and I suspect some of those spoil the next trip as well.
