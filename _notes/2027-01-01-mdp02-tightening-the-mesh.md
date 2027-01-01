---
layout: post
title: "Tightening the Mesh"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [governance, p2p, trust, cdi, protocol]
---

# Tightening the Mesh

Yesterday's session built the trust and governance foundation — equivocation detection, trust vectors, governance projections with weighted voting. Today was about tightening what's already there: removing redundancy, enforcing constraints the spec promised, and closing gaps that would bite someone downstream.

Four issues, three subsystems, no new architecture. The kind of session where every fix is small but the aggregate makes the system noticeably more correct.

## The Duplicate That Wasn't Obvious

`GovernanceSessionReporter` was being called from two places for the same message. `IntentNormaliserExtractionLayer` called `reportIfMultiIntent()` when it found multiple intents across namespaces. `GovernanceActDetector` called `reportIfMultiAct()` after aggregating across all extraction layers. Both fired for the same input, and the detector's call already subsumed the layer's — it aggregates across all layers before reporting.

![Session reporting deduplication](images/2027-01-01-mdp02-session-reporting-dedup.svg)

The fix was removal: strip the `GovernanceSessionReporter` injection and call from `IntentNormaliserExtractionLayer`, leaving `GovernanceActDetector.reportMultiActSession()` as the single reporting path. Straightforward once you see the data flow, but easy to miss in a review because both calls look independently correct — they just shouldn't both exist.

## The Constraint That Was Specified But Never Enforced

The governance spec says proposals should be validated against the proposer's trust tier. A `DID_BAN` proposal, for example, requires the proposer to be at least T3 (trust score ≥ 0.8). The `GovernanceConfig` already had `minProposerTier` per decision type. The projection already stored the config. But `proposalResult()` never checked it.

The interesting design question: where does the check go? The `EventLogProjection<S>` contract is `apply(S state, EventLogEntry entry)` — no room for trust state. Validating at apply time would mean either breaking the projection contract or embedding trust snapshots into the event payload. Neither is clean.

![Proposer tier validation at tally time](images/2027-01-01-mdp02-proposer-tier-validation.svg)

Tally time is the natural place. `proposalResult()` already receives the network trust map for vote weighting. Adding a proposer check there means validation uses current trust state — not a stale snapshot from when the proposal was submitted. A proposer who was T3 when they proposed but has since been downgraded to T1 (perhaps through equivocation detection, exactly the system we built yesterday) gets their proposal correctly rejected.

The trade-off: an invalid proposal sits in state until someone tries to tally it. But it can't pass without enough trust-weighted votes, and it gets a clean `REJECTED` outcome when tallied. Harmless.

## The Bean That Would Crash Without Its Dependency

`GitStoreProducer` unconditionally imports `GitStore`, but the `p2p-git` module is an optional Maven dependency. Any downstream consumer that excludes `p2p-git` gets a `NoClassDefFoundError` at startup. The fix: `@IfBuildProperty(name = "casehub.qhorus.p2p.git.enabled", stringValue = "true", enableIfMissing = false)` — the same pattern used by `RelayProducer`, `CacheProducer`, and every other optional bean in the cluster module. Quarkus removes the bean at build time, so the class is never loaded.

While touching `GitStoreProducer`, we also wired in optional mesh registration. Each `GitStore` collection now registers with `CollectionRegistry` when one is available via `Instance<CollectionRegistry>`. Without this, git-backed collections existed in isolation — no audit events, no mesh discoverability. The `audited` config field was restored to `GitCollectionConfig` (defaulting to `true`), matching the contract `CollectionRegistry.createCollection()` expects.

## The Protocol for Work That Hasn't Happened Yet

The P2P layer currently handles addresses as opaque strings — `.onion` compatible, no IP parsing. But there's no guardrail preventing future code from leaking transport addresses in health checks, metrics labels, or log statements above DEBUG. A single `PeerInfo.address` in a health endpoint would defeat Tor's anonymity guarantee.

This one is a protocol, not a code change. Six rules: no addresses in health responses, no IP in metrics labels, no transport addresses at INFO level or above, no accessible IP→DID mappings in the relay, transport-specific config documented as such, and no addresses in topology events. The current code is clean — the protocol makes sure it stays that way.

The coherence with yesterday's work is direct. We built equivocation detection and governance bans. The proposer tier validation we added today connects those systems — an equivocated DID's integrity drops to near-zero, their trust tier falls, and their governance proposals get rejected at tally time. That chain only works if each piece does its job correctly. Today was about making sure they do.
