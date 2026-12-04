---
layout: post
title: "The Authority Problem"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [navmesh, pathfinding, physics, sc2-emulation]
series: issue-810-navmesh-wall-graze-dp
---

# The Authority Problem

The navmesh pathfinder produces paths that graze walls. Fifty-one sample points across five TorchesAIE routes land on unwalkable tiles. The obvious fix — shrink the walkable polygon before triangulation — reduced the count to nineteen. The less obvious discovery: the remaining nineteen aren't a polygon problem. They're an authority problem.

## The Inset

The navmesh construction pipeline traces walkable boundaries from the pathgrid, simplifies them with Douglas-Peucker (ε=0.25 tiles), feeds the polygon to JTS for constrained Delaunay triangulation, and produces the triangle mesh the funnel filter routes through. The simplification step lets the polygon deviate up to 0.25 tiles from the actual walkable boundary. The funnel filter then finds the geometrically shortest path within the triangle corridor — which can run right along that deviated boundary.

The standard fix in game navigation is agent-radius erosion: shrink the walkable polygon inward before triangulation so paths can't reach the boundary. Recast/Detour does this. We added JTS `buffer(-0.5)` after DP simplification, before CDT. The 0.5-tile inset gives a worst-case clearance of 0.75 tiles from any wall tile boundary (0.5 contour offset − 0.25 DP deviation + 0.5 buffer).

![NavMesh construction pipeline — before and after inset](images/navmesh-inset-pipeline.svg)

This cut wall-graze samples from 51 to 19. The inset also handles MultiPolygon output — when a narrow isthmus splits during shrinkage, each component gets its own CDT pass. And it correctly closes passages too narrow for units: a 1-tile gap disappears after 0.5-tile inset from each side.

## The Staircase

The remaining nineteen crossings are all on diagonal walls — staircase boundaries where the walkable/unwalkable edge steps one tile at a time. The funnel filter draws a straight diagonal line through the corridor, and that line clips the corner of each staircase wall tile.

![The diagonal staircase problem](images/diagonal-staircase-problem.svg)

The path is geometrically inside the navmesh triangles. The funnel filter guarantees this. But the wall-crossing check uses `(int)` truncation: a point at (63.5, 61.0) gets mapped to tile (63, 61), and if that tile is a wall, it's flagged as a crossing.

I tried every post-processing approach I could think of. Nudging waypoints toward the nearest walkable tile centre. Inserting A\* micro-detours for wall-crossing segments. Iterative bisection. Each one reduced the count by a few, but the fundamental geometry is adversarial — any two adjacent walkable tiles connected diagonally have a straight-line segment between their centres that clips the corner wall tile. You can't fix it without either closing passages or abandoning straight-line paths.

## The Real Problem

Then it became clear. The `(int)` truncation itself is the approximation. SC2 doesn't check "which tile am I on" for wall collision. The navmesh IS the walkable area — if a unit is inside a navmesh triangle, it's walkable by definition. There is no separate tile-grid check for terrain walkability.

The EM's `enforceWall` checks `grid.heightAt((int)x, (int)y)`. The `crossesUnwalkable` safety net checks `grid.isWalkable((int)x, (int)y)`. Both use tile truncation as the authority for where units can be. The navmesh is a pathfinding overlay, but the tile grid is still the wall-collision authority. That's the approximation that needs to go.

The fix path is:

1. **Polygon inset** (done) — necessary regardless, because the navmesh boundary should be inset by a clearance margin. The inset polygon defines the walkable area more conservatively than the raw pathgrid.

2. **Spatial index for `NavMesh.locate()`** — the linear scan over 1,067 triangles per unit per tick is O(n). A grid-based spatial index makes it O(1). Already in the queue as a separate issue.

3. **`enforceWall` migration** — replace `grid.heightAt((int)x, (int)y) == WALL` with `navMesh.locate(point) == null` for terrain walkability. If the point is inside a navmesh triangle, it's walkable. The navmesh boundary (with the inset) IS the wall clearance boundary.

Building collision stays tile-based until navmesh rebuild on building placement lands. Buildings are tile-aligned and modify the terrain grid dynamically — the static navmesh can't reflect them without a rebuild.

## The Training Data Question

This matters because the EM exists to produce training data. Every tick-level divergence from SC2 physics compounds through a game — a unit that takes a slightly different route due to tile-truncated wall collision arrives at a different position, engages at a different angle, loses at a different rate. If the wall-collision authority doesn't match SC2's, the downstream divergence is systematic, not random. The fix isn't optional; it's prerequisite to any training data being valid.
