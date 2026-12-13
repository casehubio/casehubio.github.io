---
layout: post
title: "Twenty-Five Loops"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, sc2-physics, mining, worker-retargeting, calibration]
series: issue-840-initial-assignment-distribution
---

# Twenty-Five Loops

*Follows [Ask the Game Which Patch](2026-12-12-mdp01-ask-the-game-which-patch.md).*

A probe walks up to a mineral patch and finds another probe already mining it. Does it queue, or does it walk off to a neighbour? And which neighbour?

Yesterday I had a candidate for the second question and nothing for the first. Our emulator has to make both calls thousands of times a game, and a wrong call changes how far every worker walks and so how much it earns. The brief I gave Claude was short: a rule counts when it explains every recorded arrival, or each exception is explained on its own. "Fits most" is a lead.

## It's a countdown

A harvest takes 45 game loops. What decides it is how many are left when the second probe arrives. With 24 or fewer it stays and queues. With 26 or more it leaves, if there's anywhere worth going.

That leaves 25, and 25 wouldn't behave. Stay, leave, stay, stay, leave. We recorded every field the API offers for every probe and nothing separated them.

So Claude made the recorder put each probe on the same spawn slot every launch. Ten launches over the two start bases, and on each base every probe was in the identical position on every loop up to the arrival. Five stayed and five left.

![The stay-or-leave threshold, and what happens at exactly 25](images/2026-12-13-stay-or-leave-25.svg)

## The order we'd been throwing away

Our client library hands units over as a set, so nobody had ever seen the order SC2 sends them in. The raw response is a list, and SC2 reshuffles it on every loop.

At exactly 25, when the arriving probe is listed before the mining one, it leaves. Listed after, it stays. That held for 24 arrivals out of 24, on two patches and both bases.

I read it as the order SC2 steps its units in. Step the arrival first and the other probe's countdown hasn't moved yet, so it still sees one more loop. There's a single threshold of 26, and 25 is only a race for who gets processed first. The API can't confirm that, but all four combinations either side of the line agree with it.

It's good news for the emulator, which already shuffles its workers every loop. Compare the countdown at the moment the arriving worker is stepped and the odd case falls out on its own.

## Throw away the fraction

Yesterday's candidate for "which neighbour" was Manhattan distance between patch centres. It was wrong.

The real rule is cheaper. Take the straight line from the probe to each patch centre and drop everything after the decimal point. Lowest whole number wins. At one dock the pick flips between 2.996 and 3.023.

![Two patches compared by whole-number distance](images/2026-12-13-whole-number-bands.svg)

Ties go to whichever patch comes first in a scan of the map, two rows at a time. An empty patch beats one that's nearly finished, and a patch mined in the last few seconds goes to the back. Together that explained 829 sweep arrivals out of 829.

## The pylon in the corner

One part won't reduce to a rule. When another patch blocks the straight line, SC2 counts the target as farther away, and how much farther changes during a game.

We sent probes to the same spot over and over and the pick drifted between two patches. Claude predicted the switches would line up with a path query that also wobbles. It worked in one game and failed in the next.

Then we tried adding and removing a pylon, well away from anyone's path. The pick flipped on 13 of 24 removals and on 7 of the other 130 arrivals. SC2 seems to rank by its own map of walkable space, and taking a building down makes it redraw that map slightly differently.

I can't compute that from outside the game. For blocked patches the emulator will have to approximate, and I'd sooner pick that approximation knowingly than tune a constant until it looks right.

None of this is in the emulator yet. It still sends workers on about four times in a run where SC2 does it constantly. What's different now is that we have thousands of recorded decisions with known answers, so the new code can be checked one decision at a time instead of against an average walk distance.
