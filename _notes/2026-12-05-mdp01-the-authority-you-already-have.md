---
layout: post
title: "The Authority You Already Have"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [emulated-game, navmesh, pathfinding, physics]
---

# The Authority You Already Have

SC2 uses a navigation mesh as the walkability authority. A unit inside the navmesh can walk there — that's the definition. The EM's `enforceWall` check used `(int)` tile truncation instead: cast the continuous position to integer tile coordinates, check if that tile is WALL. Close enough, most of the time.

The problem shows up at diagonal staircase corners. A position like (76.8, 43.2) sits inside a navmesh triangle — genuinely walkable — but `(int)` truncation maps it to tile (76, 43), which happens to be a wall tile on the staircase diagonal. The unit gets falsely blocked. After polygon inset work, 19 of these false positives remained on TorchesAIE routes.

The irony is that the navmesh was already built and indexed. `NavMesh.locate()` with its grid-based `SpatialIndex` does O(1) point-in-triangle lookups. The walkability authority existed — `enforceWall` just wasn't using it.

## The Obvious Fix That Didn't Work

The first attempt was straightforward: replace the tile check with `navMesh.locate(proposed) == null`. If the navmesh says outside, block; if inside, allow. Single authority, clean code.

It broke ten tests. The navmesh polygon boundary — after Douglas-Peucker simplification with ε=0.25 — doesn't perfectly cover every walkable tile at the edges. Positions on walkable tiles near polygon boundaries returned `null` from `locate()`, and units froze in place. The navmesh was too strict as a sole authority for the physics backstop.

Building footprints had the same precision gap at corners. A Nexus at (10, 8) marks obstacle tiles (7-12, 5-10), but the simplified polygon boundary shifts at the corner. Position (7.5, 10.5) — exactly on the footprint edge — sits inside a navmesh triangle despite being at the building boundary.

## Relaxation, Not Replacement

The fix that worked uses the navmesh as a relaxation, not a replacement. The tile check stays as the first gate — it only fires for WALL tiles. When it fires, the navmesh gets a veto: if `locate()` says the position is inside a triangle, the tile check was a false positive from truncation. Override it.

![NavMesh relaxation: tile says WALL, navmesh overrides](images/navmesh-relaxation.svg)

```java
if (terrainGrid.heightAt(tx, ty) == TerrainGrid.Height.WALL) {
    if (navMesh == null || navMesh.locate(proposed) == null) {
        // genuinely outside — block
    }
    // inside navmesh but truncates to wall — false positive, allow
}
```

The tile check catches real walls. The navmesh catches the false positives at diagonal corners. Building footprint checks stay as a precision backstop where the navmesh boundary is loose. Each authority handles what it's good at.

## crossesUnwalkable Gets the Same Treatment

The path-graze detector in `PathfindingMovement` had the same `(int)` truncation problem. It samples intermediate points along funnel-filtered paths and flags them as wall-grazing if any sample hits a wall tile. Same false positives at the same diagonal corners — triggering unnecessary A* fallback.

Here the replacement is cleaner: `mesh.locate(sample) == null` replaces the five-point tile-cross pattern entirely. `PathfindingMovement` now also overrides `rebuildMeshes()` to stay current when buildings change the terrain grid. Wall-crossing samples on TorchesAIE dropped from 19 to 10 — the remaining 10 are genuine concave boundary clips where funnel segments exit the navmesh, correctly triggering fallback.

The marauder army test — disabled since the polygon inset work because a wall collision at (47, 96) blocked its route — passes now with P95 arrival distance of 1.019 tiles.

## What This Actually Fixed

Three things visible in the test suite. The 19 false wall-graze detections on TorchesAIE routes dropped to 10 genuine ones. The marauder NavMesh army test came back online. And wiring `rebuildMeshes()` on `PathfindingMovement` — it was a no-op before — fixed three pre-existing test failures where the pathfinder's navmesh was stale after building placement.

The deeper point: sometimes the fix isn't building something new. The navmesh with its spatial index was already there, already correct, already fast. The `enforceWall` check just needed to ask it.
