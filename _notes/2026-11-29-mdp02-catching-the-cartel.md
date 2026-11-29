---
layout: post
title: "Catching the Cartel"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [anti-gaming, trust, credibility, graph-analysis, coordination-detection]
series: issue-264-attestor-collusion-detect
---

# Catching the Cartel

Qhorus already catches the simplest form of attestation gaming: bilateral mutual endorsement. If A endorses B disproportionately, the `CollusionAwareCredibilityPolicy` flags both with `COLLUSION_SUSPECT`. The fix for that is a single ratio check per attestor — elegant and cheap.

But a group of three or more agents can inflate each other's trust scores without any single pair triggering the bilateral threshold. A endorses B, B endorses C, C endorses A. Each pair's endorsement ratio looks normal. The circle does the work.

This is the gap #264 closes.

## Three patterns, one decorator

I wanted detection that catches the structural patterns a bilateral check can't see, without touching qhorus or the ledger. The design puts three detectors behind a single CDI `@Decorator` that wraps whatever credibility policy already exists.

![Credibility policy decorator chain](images/2026-11-29-coordination-decorator-chain.svg)

The decorator reads cached results from a background analysis service. The analysis runs hourly, builds an endorsement graph from ledger data, and runs the three detectors over it. The decorator itself does almost nothing at query time — a cache lookup and a flag union.

## The three detectors

![Three coordination patterns](images/2026-11-29-coordination-patterns.svg)

**Ring endorsement** finds directed cycles in the endorsement graph. A depth-limited DFS from each node, capped at length 5, with a minimum ring length of 3 to avoid overlap with qhorus's bilateral detection. Edges need at least 2 endorsements to count — single incidental endorsements don't form an edge. Rings are deduplicated by canonical rotation: A→B→C→A and B→C→A→B are the same ring.

**Temporal clustering** groups attestations by ledger entry and verdict, then slides a 60-second window looking for 3+ attestors who submitted identical verdicts in quick succession. Independent evaluators don't converge on the same verdict within seconds. Coordinated ones do.

**Insular group detection** was the most interesting one to get right. The obvious approach — find connected components and compute an insularity ratio — has a vulnerability the spec review caught. A peripheral connector (D) who co-attests with one member of a genuine insular group {A, B, C} but attests broadly for 50 other agents merges into the component and dilutes the insularity score below the threshold, hiding the real group.

The fix is k-core decomposition as a pre-filter. Before finding connected components, iteratively strip nodes with fewer than k edges. D, with its single connection to the group, gets stripped. The genuine core {A, B, C} remains, and the insularity check catches it. K-core is O(V+E) and simple to implement in pure Java — no graph library needed.

## What the CDI wiring looks like

The decorator pattern was a spec review finding too. I'd originally proposed a `@Produces` approach, which would have caused `AmbiguousResolutionException` with qhorus's existing producer. The reviewer pointed to the platform's established `@Decorator @Priority` convention. The decorator injects `@Delegate @Any AttestorCredibilityPolicy` and transparently wraps whatever the CDI container resolves — qhorus's chain when present, `NoOpAttestorCredibilityPolicy` otherwise. No changes in qhorus needed.

A staleness guard prevents indefinite flag persistence: if the most recent analysis result is older than twice the analysis interval, the decorator passes through without flagging. This matters because the analysis service might be down, and stale coordination data shouldn't penalise attestors whose behaviour has since changed.

## The evidence model

Each finding carries structured evidence — not a reason string but a sealed interface with per-pattern records. `RingEvidence` carries the ring path and minimum edge count. `TemporalClusterEvidence` carries the entry ID, cluster size, and time span. `InsularGroupEvidence` carries the insularity ratio and group size. The anti-gaming dashboard (#267) can render pattern-specific details without parsing strings.

## What it opens up

The coordination detection layer operates on the same endorsement graph that the independence factor and diversity bonus already query from different angles. The three anti-gaming pieces — relevance-layer independence caps, credibility-layer coordination detection, and scoring-layer diversity bonus — now form a complete pipeline. Each catches a different class of gaming behaviour, and none of them require the agent being scored to do anything differently. The gaming surface for attestation-based trust is substantially smaller than it was a week ago.

The cross-repo `LedgerEntryRepository` change (two new default methods for time-range attestation queries) is minimal — the existing `findPeerAttestationPairCounts` pattern was the template, just filtered by time range instead of attestor ID set. The JPA implementation in casehub-ledger is a straightforward join query.
