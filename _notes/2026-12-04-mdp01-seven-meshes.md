---
layout: post
title: "Seven Meshes for Seven Radii"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [navmesh, pathfinding, clearance, sc2-physics]
---

# Seven Meshes for Seven Radii

SC2 doesn't give every unit the same map. A Marine sees corridors an Ultralisk can't fit through. The game computes per-cell clearance values on the pathing grid — each cell knows the maximum unit radius that can traverse it. Units filter by their own radius. What's walkable for a Zergling isn't walkable for a Colossus.

We'd been running a single navmesh for all unit sizes. The mesh was built from the walkable polygon at worker-scale clearance, and large units got the same paths as small ones. When a path led through a gap too narrow for the unit, `enforceWall` caught it at physics time — the unit bounced off the wall, the path got invalidated, and it tried again. Functional, but the routes were wrong from the start.

The fix is `polygon.buffer(-clearance)` — the Minkowski difference. JTS computes the set of positions where a circle of radius R fits entirely within the walkable polygon. Feed that eroded polygon to the CDT triangulator instead of the raw one, and the resulting navmesh excludes every gap the unit can't physically traverse. No path correction needed downstream because the paths are correct by construction.

![Per-radius clearance meshes](images/2026-12-04-clearance-meshes.svg)

SC2 has seven distinct collision radii, from 0.375 (workers, marines, zerglings) up to 1.0 (ultralisk). We build one navmesh per radius at map load. `ClearancePathfindingMovement` holds all seven and routes each unit to its radius-matched mesh via `TreeMap.ceilingEntry()`. The cost is ~14ms total on TorchesAIE at startup — two milliseconds per mesh, negligible.

The same mechanism solved the building obstacle problem. The old code marked buildings on the terrain grid, invalidated all cached paths, and hoped the navmesh still had a viable corridor. When it didn't — which was common on coarse meshes — the pathfinder fell back to tile A*. Now `rebuildMeshes()` rebuilds all seven meshes from the modified terrain grid whenever a building is placed or destroyed. The tile A* fallback is gone. Every path is navmesh-quality.

Along the way, `NavMesh.locate()` got a grid spatial index — 8×8 cells, triangles bucketed by bounding box. Point location went from linear scan over all triangles to O(1) cell lookup plus a small constant scan. On TorchesAIE with 708 triangles the difference is 3.44 µs down to 0.10 µs per lookup. With seven meshes being queried per tick instead of one, the index matters.

The design question that shaped the session was whether to bin units into three clearance classes (small/medium/large) or build a mesh per distinct radius. Three classes would have been cheaper — three meshes instead of seven — but it's an approximation. A Stalker (0.625) routed through a mesh eroded for Immortals (0.75) gets excluded from gaps it could actually traverse. SC2 doesn't bin. Each radius gets its own navigable space. Seven meshes at two milliseconds each is not a cost worth optimising away.
