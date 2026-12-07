---
layout: post
title: "Interval Arithmetic for Rule Validation"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, validation, constraint-analysis, interval-arithmetic]
---

# Interval Arithmetic for Rule Validation

The rule language has had a `ConsistencyCheck` since the early days of the compositional layer — it catches contradictory enum assertions on single-valued properties ("status is PAID and status is OVERDUE" on the same invoice). Useful, but narrow. It knows nothing about numeric ranges, nothing about group structure, and nothing about the difference between a contradiction and a redundancy.

I wanted a validator that could answer harder questions. "Amount greater than 100 and amount less than 50" is obviously impossible — but `ConsistencyCheck` doesn't see it because it only tracks enum sets, not numeric bounds. "Amount greater than 50 and amount greater than 30" isn't wrong — the rule still works — but the second condition adds nothing, and an author should know that. And when you nest conditions inside `any of` or `none of` groups, the interactions get richer: a branch inside an `any of` that can never be satisfied is dead code, and a `none of` whose branches cover the entire value domain is a tautology that always fails.

The solution is interval arithmetic. Each `Compare` or `Between` clause with a literal anchor maps to an interval — `amount > 100` becomes `(100, ∞)`, `amount ≤ 50` becomes `(-∞, 50]`, `between 10 and 90` becomes `[10, 90]`. Negation produces complements: `NOT between 3 and 7` becomes `(-∞, 3) ∪ (7, ∞)` — two disjoint intervals, which is why the representation needs an `IntervalSet`, not a single `Interval`.

Enum properties use discrete sets instead of intervals, but the operations are the same: intersection, union, complement. `State(status, PAID, negated=true)` becomes `{OVERDUE, PENDING}` — the complement of `{PAID}` against the full enum domain from the model descriptor.

![Rule validation architecture](images/rule-validation-architecture.svg)

The group structure drives what constitutes a problem. In an `All` group (conjunction), we accumulate constraints per property by intersection. If the intersection empties — contradiction. If a new constraint doesn't narrow the existing interval — the condition is redundant. In an `Any` group, each branch is independent: a branch that's internally contradictory is unreachable, and a branch fully subsumed by another is dead weight. `None` groups are the most interesting: if the union of all branch constraints covers the entire domain, the `none of` can never be satisfied — no value exists that fails all branches simultaneously.

`ExactlyOne` checks pairwise overlap between branches (two branches that can both be true violates the exclusivity guarantee), and `AtLeast(n)` counts how many branches are structurally satisfiable — if fewer than n, the group is impossible regardless of data.

The analysis runs bottom-up. Nested groups are analysed first, their internal diagnostics collected, then their combined constraint participates in the parent group's analysis. A nested `All` group inside an `Any` group contributes its intersected interval as one branch of the disjunction.

This subsumes `ConsistencyCheck` entirely — both the property constraint analysis (now interval-based instead of enum-only) and the relation assertion checking (ported unchanged but now group-aware). `ConsistencyCheck` is deleted. The entry point is `RuleValidation.validate(ConditionGroup, ModelDescriptor)`, called by `RuleParser` after tree assembly. Errors reject the rule; warnings (tautologies, redundancies) pass through on the accepted result for the authoring loop to surface.

One design choice worth calling out: the analysis is strictly literal-anchored. `amount > 100` against a known literal works. `amount > price` against another property doesn't — that's relational constraint solving, a fundamentally different problem. The interval-per-property model handles the common case (thresholds are almost always literals in business rules) without pretending to solve the general case. If cross-property analysis is ever needed, a constraint graph would add inter-property edges alongside the existing per-property intervals — not replace them.

The `VerificationResult` type gained a structural change to support this: separate `errors` and `warnings` lists, with `passed()` computed from errors only. The old flat `failures` list with a stored `passed` boolean had a correctness hazard — `new VerificationResult(true, someListWithErrors)` was silently wrong. The new shape makes that impossible.
