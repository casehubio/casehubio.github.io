---
layout: post
title: "Closing the ownership gap in rule language verification"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, verification, consistency, nlp]
---

# Closing the ownership gap in rule language verification

Round 11 experiments on the natural language compositional layer surfaced a class of wrong accept that conservation checks can't see. Statement N148 — `"Anna's dog is owned by Mark"` — passes every existing verification stage. The construction rules are satisfied. Conservation holds: every word in the input appears in the tree. The tree is well-formed. But it's nonsense. A pet can't have two owners.

The gap: `ConsistencyCheck` already catches contradictory property values — if a tree says an invoice is both OVERDUE and PAID, that's rejected. But it had no equivalent for relations. `RelationDescriptor` carried no cardinality information at all. The model knew that `Customer.invoices` returns `List<Invoice>`, but once that became a relation in the descriptor, the multiplicity was lost.

## What cardinality buys you

The fix starts at the type system. `RelationDescriptor` gains a `boolean singleValued` field, mirroring `PropertyDescriptor.singleValued()`. `ReflectionModelProvider` sets it from the Java return type: `List<Entity>` → multi-valued, bare `Entity` → single-valued.

The interesting part is inverse relations. The provider already auto-registers them — if `Customer` has `List<Invoice>`, then `Invoice` gets an inverse relation back to `Customer`. The cardinality flips: a customer can have many invoices, but each invoice belongs to one customer. This is standard ORM one-to-many ↔ many-to-one semantics, and it's where the N148 detection lives. The inverse `owner` relation, inferred from a forward `List<Entity>` collection, is single-valued.

## The detection algorithm

`ConsistencyCheck` already walks the clause list collecting property assertions per thing. I added a parallel pass for `Clause.Exists` nodes. For each `Exists(owner, relation, ...)`, the check finds the inverse relation in the model. If the inverse is single-valued, it records the owner. Two different owners asserting the same relation means the target thing would need two entries in a single-valued inverse — a contradiction.

![Verification pipeline before and after](images/consistency-check-pipeline.svg)

The check doesn't change the pipeline structure. `VerificationPipeline.verify()` already calls `ConsistencyCheck.check()` as its final stage. The extended check runs at the same call site, using the same `ModelDescriptor` that's already passed in.

## What it doesn't catch

The implementation handles the "two owners claim the same relation" pattern — the primary N148 case. A broader class of conflict exists: navigating forward then asserting a different backward target (`Nav(Nav(Anna, pets), owner) = Mark`). That pattern requires cross-referencing navigation paths, which is more complex and hasn't surfaced in experiments yet. If it does, the detection extends naturally from the same `ConsistencyCheck` class.

The check also can't detect conflicts across separate items — it operates on the clause list within a single verification call. Cross-item consistency is a different problem, and the current item-scoped check is the right granularity for the matching pipeline.
