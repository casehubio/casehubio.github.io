---
layout: post
title: "The Half-Tile Gap That Froze the Army"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [navmesh, pathfinding, emulated-game, army-movement]
---

# The Half-Tile Gap That Froze the Army

Three SC2 emulated game tests had been failing for weeks — all army pathfinding. A Stalker told to walk past a Gateway would take two steps diagonally, then freeze forever. The same unit told to route around an incomplete Hatchery would barely move. A NavMesh accuracy gate was off by 0.077 tiles.

The symptoms looked unrelated. They weren't.

## Where the Boundary Was Wrong

The NavMesh is built from a contour trace of the terrain grid. Walkable regions become the navigable polygon; non-walkable regions become holes cut from it. The ContourTracer walks the Moore boundary of each region and places vertices at **tile centres** — `(cx + 0.5, cy + 0.5)` for every border tile.

For a 3×3 Gateway at position (8, 8), the obstacle marks tiles (6, 6) through (9, 9) on the grid. The hole boundary sits at the centres of those tiles: (6.5, 6.5) to (9.5, 9.5). The actual obstacle extends to the tile edges at (6, 6) to (10, 10). That leaves a half-tile gap between where the NavMesh thinks the obstacle ends and where it actually does.

![NavMesh hole boundary before and after expansion](images/2026-12-08-navmesh-hole-boundary.svg)

The NavMesh triangulation fills the gap with walkable triangles. The pathfinder routes through vertices on the hole boundary — (6.5, 9.5), (9.5, 9.5) — which sit on obstacle tiles. `enforceWall` sees the unit stepping onto an obstacle tile and rejects the move. `invalidatePath` clears the cached route. Next tick, the same path is recomputed, the same step rejected. The unit oscillates at the obstacle edge, permanently stuck.

## The Fix

Two changes, both small:

**NavMeshBuilder** now expands every hole polygon by 0.55 tiles using JTS `buffer()` before cutting it from the walkable polygon. The expanded boundary covers the full tile extent of the obstacle — the NavMesh no longer has triangles over non-walkable tiles.

**`crossesUnwalkable`** in PathfindingMovement gained two improvements. It now checks `grid.isWalkable()` on every waypoint and sample, not just `mesh.locate()`. And the sampling density increased from one sample per tile-width to one per 0.4 units — matching the line-of-sight check in A* path smoothing. Short segments between closely-spaced waypoints were being checked with a single endpoint sample, missing intermediate crossings entirely.

The expanded boundary is the primary fix. The grid walkability check is the safety net — if any future NavMesh path somehow still routes through an obstacle tile, it falls back to A* rather than freezing.

## Why 0.55 and Not 0.5

A buffer of exactly 0.5 places the expanded boundary at x = 6.0 for a tile-centre at x = 6.5. Java integer truncation: `(int) 6.0 = 6`. Tile 6 is an obstacle. The 0.05 margin pushes the boundary to x = 5.95, truncating to tile 5 — walkable. The right long-term fix is a marching-squares contour that traces tile edges directly instead of tile centres, but the buffer is correct and the safety net catches any residual disagreement.

The P95 centroid error on the NavMesh accuracy gate dropped from 1.577 to 1.325 tiles — the expanded holes route paths slightly further from obstacles, which happens to be closer to SC2's actual pathfinding behaviour.
