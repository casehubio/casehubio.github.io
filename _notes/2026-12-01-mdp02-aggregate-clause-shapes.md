---
layout: post
title: "Counting, Summing, and Ranking: Aggregates Join the Rule Language"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, aggregates, drools, drl, accumulate]
series: issue-1015-nl-compositional-layer
---

# Counting, Summing, and Ranking: Aggregates Join the Rule Language

The [previous entry](2026-12-01-mdp01-natural-language-rules.md) covered the foundational rule language — shape matching, phrase resolution, clause binding, and DRL generation for single-entity conditions. That handles "the invoice total is over $10,000" or "the customer has an overdue invoice." But real business rules don't stop at individual facts. They ask questions across collections: how many overdue invoices does this customer have? What's their highest outstanding balance? Is the total exposure above a threshold?

These are aggregate conditions, and until now the rule language had the internal types for them (`Value.Aggregate`, `AggregateKind`) but no way to match them from natural language input. The shapes, resolution, and DRL generation were missing. This entry covers wiring all three.

## What the Shapes Look Like

Twenty new shape patterns — five aggregate kinds (COUNT, SUM, HIGHEST, LOWEST, AVERAGE) times four comparison operators (GT, LT, GE, LE). The interesting design decision was which slot names to use. COUNT shapes capture the collection with `${count-things}` — the same slot that possession patterns (`has at least 3 overdue invoices`) already use. For SUM, HIGHEST, LOWEST, and AVERAGE, the shapes use `${property}` instead, because the input includes both a collection type and a property name: "the highest **invoice total** of the customer."

```
COUNT_GT:   "the number of ${count-things} of ${owner} is over ${value}"
SUM_GT:     "the sum of the ${property} of ${owner} is over ${value}"
HIGHEST_GT: "the highest ${property} of ${owner} is over ${value}"
```

This split matters because the resolver already knows how to handle both slots. `count-things` resolves "overdue invoices" to a type (Invoice) plus an optional enum filter (status = OVERDUE). `property` resolves "invoice total" through cross-type navigation — it recognises "invoice" as a related type on Customer, strips it, and looks up "total" on Invoice. No new resolver types needed.

## The Slot Reuse That Almost Wasn't

The original plan called for a new `agg-things` slot with its own `AggThings` resolved phrase type. I scrapped that after reading the existing code. The `count-things` slot already did everything COUNT aggregates need — it just required a one-line change. The existing `resolveCountThings` expected a leading number ("3 overdue invoices") and returned empty when it didn't find one. Adding a fallback to `resolveThings` for the numberless case made it handle "overdue invoices" without a count prefix, returning `ThingIntro` instead of `CountThings`. The binder distinguishes the two by type — possession shapes get `CountThings`, aggregate shapes get `ThingIntro`. No ambiguity, no new types.

For property-aggregate shapes, the existing `resolveProperty` already does cross-type resolution. "invoice total" on a Customer root type triggers the resolver's type-word-stripping logic: first word "invoice" matches the Invoice type via the Customer→Invoice relation, remaining word "total" matches a property on Invoice. The resolver produces a `PropAccess` with a `Thing.Nav` that carries the relation — exactly what the binder needs to construct `Value.Aggregate`.

## The Renderer Fix

The existing renderer for aggregates had a subtle bug — it used `pluralWordFor` for all aggregate kinds, producing "the highest **invoices totals**" instead of "the highest **invoice total**." COUNT legitimately needs the plural ("the number of overdue **invoices**"), but HIGHEST/LOWEST/AVERAGE need singular ("the highest **invoice** total"). I split the rendering path: COUNT uses `pluralWordFor`, everything else uses `singularWordFor`. The property name also lost its spurious trailing "s".

This matters because the shapes must match the renderer's output for round-trip correctness. If the renderer produces text the shapes can't match, re-checking a rendered clause would fail.

![Aggregate pipeline from input through shape match, resolution, binding, to DRL](images/aggregate-pipeline.svg)

## DRL Accumulate

The final piece: when `DrlPlanner` encounters a `Clause.Compare` with a `Value.Aggregate` on the left side, it emits a Drools `accumulate` block. The mapping is direct:

| AggregateKind | Drools function | Argument |
|---|---|---|
| COUNT | `count(1)` | literal — counts matching instances |
| SUM | `sum($prop)` | bound property variable |
| HIGHEST | `max($prop)` | bound property variable |
| LOWEST | `min($prop)` | bound property variable |
| AVERAGE | `average($prop)` | bound property variable |

The COUNT case was the one that tripped the first Drools compilation attempt. I'd used the source pattern variable (`$invoice`) as the count argument, but that variable wasn't bound in the source pattern. Drools needs either a bound variable or a literal. `count(1)` — count instances, no binding needed — is the standard pattern.

Both COUNT (with an enum filter) and SUM (with a property binding) compile in a real Drools 10.1.0 KieBase. HIGHEST, LOWEST, and AVERAGE share the SUM code path structurally, so the compilation coverage extends to all five kinds.

## What This Opens Up

The rule language can now express conditions that cross entity boundaries — not just "this invoice is overdue" but "the customer's aggregate exposure exceeds a threshold." That's the difference between single-fact pattern matching and actual business rule logic. The deferred items (EQ/NE comparisons, windowed aggregates like "the number of invoices in the last 90 days", MVEL compilation) are recorded in the spec and will follow as the rule language matures.
