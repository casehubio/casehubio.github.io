---
layout: post
title: "Vouching Has Consequences"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, trust, accountability, vouch-policy]
---

# Vouching Has Consequences

The vouch mechanism in qhorus's trust system had a gap you could drive a truck through. Alice vouches for Bob, Bob's trust gets seeded — and then Bob proceeds to fail every commitment he takes on. Alice? No consequences. Her trust stays exactly where it was.

`VouchPolicy.computeVoucherPenalty()` existed. It computed the right number. Nothing called it.

The problem was structural. `TrustProjection` processes events one at a time — VOUCH events seed the vouchee's trust, FAILED events lower it. But it had no memory of *who vouched for whom*. When Bob's trust dropped, the projection had no way to find Alice and penalise her.

![Voucher penalty feedback loop](images/2026-12-31-mdp08-voucher-penalty-loop.svg)

The fix is three things. First, `TrustState` tracks vouch relationships — a map from vouchee DID to the set of DIDs that vouched for them. Second, `TrustProjection` records these relationships when it processes VOUCH events. Third, after every negative commitment event (FAILED, EXPIRED, DELEGATED), it checks whether the affected DID has vouchers and runs the penalty computation against each one.

The penalty targets INTEGRITY specifically. Vouching for an untrustworthy peer is a judgment failure, not a competence or reliability problem. The penalty only fires once the vouchee drops below T1 — the first tier boundary. Above that, failures are normal variance. Below it, the pattern is clear enough to reflect on the voucher.

One design choice worth noting: the penalty is computed fresh on every negative event, not just the one that crosses the threshold. A vouchee who keeps failing keeps generating penalties for their vouchers. This is aggressive but defensible — the voucher's exposure should scale with the vouchee's continued misbehaviour, not cap at a single hit.

`TrustProjection` takes the policy through an optional constructor. The no-arg constructor still works exactly as before — no policy, no penalties. `QhorusPeer` wires it up when trust is enabled. Five lines changed in the peer, most of the work is in the projection and state.

The gap this closes is part of the D2 Layer 4 spec: if a vouchee misbehaves, the voucher's trust drops. Without it, vouching is free — no skin in the game, no accountability. With it, the trust graph becomes self-correcting.
