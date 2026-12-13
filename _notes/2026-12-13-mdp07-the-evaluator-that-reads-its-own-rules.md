---
layout: post
title: "The Evaluator That Reads Its Own Rules"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, boundary-examples, evaluator, mutation-testing, java21]
series: issue-1023-rule-language-4of5-evaluator-boundary
---

# The Evaluator That Reads Its Own Rules

*This continues from [Showing Both Sides of the Limit](2026-12-13-mdp02-showing-both-sides-of-the-limit.md), which covered the design of the boundary example format. Here I'm writing about actually building the thing.*

The design said: build a pure-function evaluator that takes a parsed `RuleTree` and a world of facts, and returns a verdict. The boundary generator would use it repeatedly — constructing candidate worlds, firing the evaluator, adjusting values until the boundary materialised.

Both looked straightforward on paper. The implementation had other ideas.

## The implicit subject problem

The first thing I hit was the binding ID question. The evaluator needs to resolve `Thing.Bound(BindingId(X))` references in the clause tree to actual `FactObject` instances in the world. For a rule like `the invoice total is over $10,000`, the invoice needs to be somewhere in the world at some known key.

My initial plan was to find the bindings by walking the parsed tree looking for `ConditionItem.Intro` items — the place where new entities get introduced. That's what the API suggests: `Introduction(BindingId id, TypeId type, ...)` exists for a reason.

It turned out the parser doesn't produce `Intro` items. The `ScopeWalker` builds an internal binding registry but only emits `ConditionItem.Line` and `ConditionItem.Nested`. All clauses use `Thing.Bound(BindingId(0))` for the implicit subject — a constant defined in `ClauseBinder`:

```java
private static final Thing IMPLICIT_SUBJECT = new Thing.Bound(new BindingId(0));
```

So the entire evaluator simplifies: for all the billing model rules, the world is `{BindingId(0) → subject_fact}`. The subject's type is deduced from the clause itself — `Compare` clauses carry it in `property().owner()`, `State` carries it in `property().owner()`, `Exists` in `relation().owner()`.

This also solved the boundary generator's subject-detection problem. I'd written a method that guessed the type by looking at the first entry in the model's type list, which obviously got it wrong — `Customer` before `Invoice`. Switching to `property().owner()` fixed it.

## TypeId is not what you think

The other surprise: `TypeId` takes two arguments, not one. It's `TypeId(String namespace, String name)`, where namespace is the model name passed to `ReflectionModelProvider.build()`. Every test I'd written with `new TypeId("Invoice")` was wrong.

Looking at how `ReflectionModelProvider` builds the descriptor:

```java
var typeId = new TypeId(modelName, typeName);
```

So for the billing model: `TypeId("billing", "Invoice")`, `TypeId("billing", "Customer")`. Once I saw this, it also explained the `RelationDescriptor` matching — I'd been trying to call `rd.relationId()` which doesn't exist. The descriptor's `memberId().name()` gives the relation name; `targetType()` gives the target's simple name, and you reconstruct the full `TypeId` as `new TypeId(owner.namespace(), rd.targetType())`.

## What the evaluator actually does

The evaluator is a pure function over `RuleTree` and `EvalWorld`. Java 21's sealed interfaces handle the dispatch cleanly.

![Evaluator architecture](images/2026-12-13-evaluator-architecture.svg)

`EvalOutcome` is a sealed interface with three cases: `Fires.INSTANCE`, `DoesNotFire.INSTANCE`, and `Unsupported(String reason)`. The unsupported case covers everything outside the stated scope — `DateRelation`, `Change`, `NameType`, windowed `Exists` — and propagates cleanly through the group evaluators without crashing.

The group evaluation follows standard logic: `All` short-circuits on first `DoesNotFire`, `Any` short-circuits on first `Fires`, and both propagate `Unsupported` immediately (treating it as unknown rather than false).

## The boundary generator pipeline

The generator does four things in sequence:

![Boundary generator flow](images/2026-12-13-boundary-generator-flow.svg)

For each `Compare` leaf clause, it constructs two worlds — one that just misses the threshold, one that just clears it — and verifies both sides with the evaluator before adding the row. The row only appears if the left world returns `DoesNotFire` and the right returns `Fires`. This means redundant conditions (ones that can't decide the outcome alone) produce no rows, which is correct — they're not boundaries worth showing.

The step size matters for precision. MONEY properties use 0.01 rather than 1, so a `> $10,000` rule shows `$10,000.00: does not fire | $10,000.01: fires`, not `$9,999: does not fire | $10,001: fires`.

## What the review caught

I had the evaluator returning `null` from `resolveValue` when a property wasn't in the `FactObject.props` map — that null then flowed silently into `compare()`, which calls `left.equals(right)`. NPE, with no hint of where it came from.

The fix is to return `Unsupported` immediately when the property is absent, which propagates correctly up the call stack. Same issue with missing bindings: `EvalWorld.resolve()` threw `IllegalArgumentException` when a binding wasn't present. That throw was surfacing as an unchecked exception from methods that promised to return `EvalOutcome`. Changed to `world.bindings().get()`, which returns null and lets the existing null-check in the caller handle it as `Unsupported`.

A subtler bug: the `boundaryNonFiring` method was ignoring the step size entirely, always subtracting or adding `BigDecimal.ONE`. The `boundaryFiring` method used the step correctly. The asymmetry was invisible in integer-valued tests (step=1 either way), but would have shown wrong values for MONEY properties.

The lint checkers — `checkRedundantCondition` and `checkDeadAlternative` — were only testing whether mutants behaved differently on the `firingWorld` side of each boundary row, not the `nonFiringWorld` side. A condition that only matters by preventing firing would appear redundant. Added the nonFiringWorld check to match what the end-to-end test was already doing.

## What's next

The evaluator and generator only cover `Compare` conditions for boundary rows. `State` conditions (enum values) and `Exists` conditions (relation membership) don't yet generate rows — the boundary for "invoice is overdue vs. pending" requires a different kind of world manipulation than a numeric threshold shift. That's the next natural extension.

The whole assembly — evaluator, generator, mutant generator, lints, renderer — is in `rule-language` only, with no new dependencies. Everything that follows (the display layer, the authoring tool integration) can depend on it without touching Quarkus or JPA.
