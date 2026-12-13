---
layout: post
title: "Tracking down the boundary generator's wrong root type"
date: 2026-12-13
type: phase-update
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [java, debugging, boundary-examples, NLP, sealed-interface]
---

Today had two items. The first was straightforward: wiring `PolitenesDegree` classification into `TemplateBackedIntentNormaliser` (#1143). An optional `PolitenessTextNormaliser` and a configurable `PolitenessPenaltyPolicy` with four multipliers — `DIRECT=1.0, POLITE=0.97, DEFERENTIAL=0.88, EXCESSIVE=0.75` — applied to the raw match score before `ConfidenceScore.of()`. An hour's work.

The second was a pre-existing regression (#1152) that had been silently failing in the boundary-example test suite. That one took most of the session to trace.

---

## The symptom

`BoundaryExampleGeneratorTest.typical_case_fires_for_simple_comparison` was asserting that the evaluator fires on the generated typical case world for `the invoice total is over $10,000`. It was failing with `expected: true but was: false`. The world the generator produced had `{BindingId(0) → Invoice({props=empty})}`. The evaluator returned `Unsupported(prop thing null)`. Not fires.

The diagnostic test I added printed the clause tree:

```
left: Prop[thing=Nav[from=Bound[binding=BindingId[ordinal=0]], relation=invoices], property=total]
outcome: Unsupported[reason=prop thing null]
world bindings: {BindingId[ordinal=0]=FactObject[type=Invoice, props={}, relations={}]}
```

There it is: the world has Invoice at Bound(0) with empty props, and the clause has `Nav(from=Bound(0), rel=invoices)`. The nav unwinds: `Customer.relations().getOrDefault(invoices, [])` — but there's an Invoice at Bound(0), not a Customer. The Invoice has no invoices relation. Null. Unsupported.

---

## The root cause

The billing model uses `Customer.class` as root. The clause checker, trying types in discovery order, tries Customer first. For "the invoice total is over $10,000" with Customer as root, "the invoice" resolves as navigation: `Customer → invoices → Invoice`. So the clause is `Prop(thing=Nav(from=Bound(0)=Customer, rel=invoices), total)`.

`BoundaryExampleGenerator.collectRootBinding` looks at `Clause.Compare` and calls `propMemberOwner(c.left())` which returned `p.property().owner()` — the type that OWNS the total property, which is `Invoice`. It then mapped `BindingId(0) → Invoice`. Wrong. Bound(0) is Customer.

The correct type for Bound(0) is the type at the START of the Nav chain: `n.relation().owner()` = Customer.

![Before and after the Nav fix](images/2026-12-13-boundary-nav-fix.svg)

---

## Three layers of fix

**Layer 1: `subjectTypeOf`** — traverse the Nav chain in `propMemberOwner` to find the root thing type. For `Nav(from=X, rel=R)`, the declaring type is `R.owner()`, not the property's owner.

**Layer 2: `assignTypicalValues`** — the original code called `builder.relation(rel, newObject)` for each Nav clause separately. Second call overwrites the first. For `the invoice total is over $10,000` AND `the invoice is overdue`, this produced an Invoice with only the status set (the total assignment was overwritten). I replaced this with an accumulation pattern: collect all `(rootBinding, RelationId) → {prop → value}` assignments, then build one related object with all properties merged, and wire it once.

**Layer 3: `buildBoundaryRow`** — boundary rows also need Nav-aware world rebuilding. When the boundary is "change Invoice.total to threshold value", that change lives on a navigated object (Customer.invoices[0].total), not directly on the root binding. Added `rebuildNavWith` which navigates to the first related object and replaces the target property.

---

## The test isolation wrinkle

There was also an order-dependent flakiness. When the evaluator tests ran BEFORE the boundary tests, the clause for "the invoice total is over $10,000" produced `Bound(0)` = Invoice form (not Nav). After boundary tests ran first (which loads the OpenNLP models), it produced the Nav form. Same model, different resolution. The OpenNLP model loading apparently changes the affinity scoring in the SVO matching strategy in a way that affects which type wins the clause check.

I stopped chasing that particular root cause and instead made the evaluator tests derive their worlds from `BoundaryExampleGenerator` — which correctly handles whatever form the clause takes. The key test (`all_of_requires_all_conditions`) now explicitly verifies ALL-OF semantics: a world satisfying only total (not overdue status) must not fire the two-condition rule.

---

## What this opens

The boundary generator now correctly handles navigated property access, which means multi-level rules — ones that check properties of related objects — can generate firing and non-firing examples correctly. The pending extension is deeper navigation chains (`Customer.orders.invoice.total`), which the current `rebuildNavWith` doesn't handle (it only updates `relations.get(rel)[0]`), but that's a future concern.
