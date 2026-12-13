---
layout: post
title: "Showing Both Sides of the Limit"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, boundary-examples, mutation-testing, authoring]
series: issue-1023-rule-language-4of5-evaluator-boundary
---

# Showing Both Sides of the Limit

The rule `the invoice total is over $10,000` and the rule `the invoice total is at least $10,000` look identical to a reader who is not paying close attention. They differ by exactly one value at the boundary: 10,000 fires for one and doesn't fire for the other. That one value is the thing worth showing.

Sub-project 4 of the NL compositional layer builds exactly this — a boundary example generator that takes a parsed rule tree and produces a table where each row shows both sides of one threshold, with the typical firing case as an anchor.

## Form D — the presentation that survived the experiments

The design went through 11 rounds of experiments. Form D was the one that worked:

```
TYPICAL CASE — fires: invoice (status OVERDUE, total $12,000); ...
  1   invoice status   DRAFT: does not fire  |  OVERDUE: fires
  2a  invoice total    $10,000: does not fire  |  $10,001: fires
OTHER CASE (so that condition 2b decides) — fires: ...
  2b  latest payment   90 days ago: does not fire  |  91 days ago: fires
```

![Form D structure](images/2026-12-13-boundary-examples-form-d.svg)

The earlier forms failed in predictable ways. Greedy set cover (Form A) produces a set that kills every mutant but has no stable reference — every value sits on a boundary and there is no concrete example to anchor on. "Typical case plus one at-the-limit neighbour per condition" (Form B) sounds reasonable but loses killable mutants on 11 of 12 test rules because it only shows one side of each limit. Form D shows both sides and anchors them to a concrete case. At 20 leaves it produces 61 candidates in about 2 ms without a solver.

## How the evaluator makes it possible

Generating Form D requires evaluating thousands of candidate worlds — slight variations of the typical case with one property changed at a time. That can only be done cheaply with an in-process evaluator of the typed tree.

The evaluator (`RuleEvaluator`) takes a `RuleTree` and an `EvalWorld`:

```java
record EvalWorld(Map<BindingId, FactObject> bindings) {}
record FactObject(TypeId type, Map<MemberId, Object> props,
                  Map<RelationId, List<FactObject>> relations) {}
```

`FactObject` is a pure data record — properties are Java values (`BigDecimal`, `EnumValueId`, `LocalDate`), relations are navigable lists. No CDI, no reflection. The evaluator short-circuits on the first `all_of` failure, so checking a 20-leaf rule against 61 candidates takes the milliseconds the experiments predicted.

## What the row keep/discard rule means

A boundary row is kept only if the condition being shown decides the outcome in both cells. This is the critical invariant. If changing condition 2a doesn't change the outcome (because condition 1 alone would suffice), the row for 2a is discarded — it would be misleading to show it as if it matters when it doesn't. The same test that generates the rows is also the first lint: a condition for which no row can be generated where it decides the outcome is flagged as redundant.

## Three lints from the same machinery

The mutation set that checks the generated examples also powers three lints:

- **Never fires** — no world makes the rule fire (detected when typical case construction fails)
- **Dead alternative** — an `any_of` branch that never decides the outcome on any row
- **Redundant condition** — a drop-condition mutant that is not killed by any row

In the experiments, all three found seeded defects with no false positives on 12 clean rules.

## What this session produced

The brainstorm and design work is complete. The key decisions:
- Evaluator lives in `rule-language` (no new module)
- Scope: `Compare`, `Between`, `State`, `Exists`, `Not`, `SameThing`; `DateRelation`, `Change`, `NameType` return `Unsupported`
- Fact representation: `FactObject` — map-based record, `Object` values, navigable relations
- Step sizes default from `ValueKind`: MONEY → $0.01, NUMBER → 1, DATE → 1 day

Implementation plan is in `docs/plans/2026-12-13-evaluator-boundary-examples.md`. Next session picks up from `work continue` and runs `executing-plans`.
