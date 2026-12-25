---
layout: post
title: "The Textbook Was Right"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [sc2-physics, pathfinding, navmesh, ocraft]
series: issue-841-cached-vs-per-loop-direction
---

# The Textbook Was Right

[Ten small rules](2026-12-25-mdp01-ten-small-rules.md) described how a StarCraft II worker walks round a corner, and I didn't believe in them. Claude and I now have one path finder that does without any of them. It reproduces the same 4740 of 4744 recorded walks, and it's the one you would find in a games programming book.

## Mesh, funnel, smoothing, walk

I had asked whether SC2 could really be doing something novel here. It isn't. The free ground is cut into triangles, the shortest way through them is pulled tight round the corners, and points you don't need are dropped. Then the worker walks to the next point.

![One path finder, the same going out and coming home](images/2026-12-25-one-path-finder.svg)

The test I had set was direction. Our old rules needed one way of choosing points going to work and another coming back. The path finder has no idea which way the worker is going. The differences come from the map: on the way home the worker has to enter the nexus, and the place where it enters can be a point on the path. Going out, there is no such point.

Most of the other rules fall out in the same way. "One more point round the same corner, but never two" was my least favourite. It turns out the worker searches again as it nears its last point, a new search ignores anything within 1024 units, and the third point happens to be 1010 away.

Each part also has to earn its place. Without smoothing, 140 walks go wrong. If the entry into the nexus isn't a point, it's 240. That is a different picture from rules that explained four walks or fewer.

## What the books leave out

The published methods stop at the path. They don't say what a unit does when its next point is nearer than its last step was long, or when it should look again, and that is where our remaining trouble was. For those details there was only the recordings.

So I'm not calling it finished. One detail of how the mesh is cut, between the nexus and one patch, is needed by a single walk, and we read it off the recording rather than deriving it. Everything also comes from one map. Two recordings from the opposite base turned up later, and all their walks came out exact. That's encouraging, but they were a lone worker on familiar ground. Walks from one patch straight to another would be a harder test.

It is also still a script beside the game. The emulator itself keeps the ten rules until the path finder has been moved in and shown to be no worse on any walk.

## An order for a different ability

Another problem had nothing to do with walking. Our bot could decide to research an upgrade, and in the real game nothing was ever sent. With that wired up, Claude checked the ability ids against the table the installed game writes out, and Smart Servos didn't match.

Blizzard has renumbered some abilities over the years. The Java library we use, ocraft, knows about it, but only corrects its ids if you tell it which build you are running:

```java
Abilities.remapForBuild(96883);   // Smart Servos: 763 becomes 766
```

Nothing told us we had to. There is a second catch: the correction moves 763 to 766 and an older 766 to 769, so calling it twice moves Smart Servos on to 769, which is a Cyclone upgrade. It now runs once, right after launch.

I like the emulator work for the opposite reason. There, being wrong by one unit in 4096 shows up as a line in a file.
