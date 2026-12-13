---
layout: post
title: "Rule language 5/5: event sequences reach the engine"
date: 2026-12-13
type: phase-update
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [java, drools, cep, rule-language, event-sequences, sealed-interface]
---

The fifth and final sub-project in the natural-language rule layer is done. `in order:` blocks — the outline syntax for expressing event sequences — now parse, type-check against the data model, and compile to real Drools DRL that fires on live event streams. It's the first time authored text like:

```
Rule: fraud pattern
When all of the following hold:
- in order:
  - a login fails
  - a transfer occurs
  within 10 minutes
then:
- alert the case manager
```

produces actual Drools temporal patterns that a KIE engine executes.

---

## Three layers, all the way down

The rule language has always had a three-layer architecture: structural parse (text → `StructuralTree`), semantic typing (`StructuralTree` → typed tree with model-validated nodes), and DRL compilation (typed tree → Drools). The first four sub-projects built this pipeline for forward rules, definitions, and runtime matching. This one extends all three layers for event sequences.

![Event sequence pipeline](images/2026-12-13-rule-lang-5-pipeline.svg)

The structural layer got a new `StructuralItem.Sequence` variant in the sealed hierarchy, alongside the existing `Line` and `Group`. The tricky part here isn't the step types themselves — `EventLine`, `Repetition`, `AbsenceTimeout`, nested `in order:` — it's the modifier lines. In an `in order:` block, `within 10 minutes`, `with no reset in between`, and `for the same account` are not dashed items; they sit at the same indentation as the dashed steps but without a leading dash. The parser needs to tell them apart from clause lines, and the original `parseGroupItems` structure assumed everything at a given indent level was either a dashed item or skippable whitespace. I had to introduce a separate `parseSequenceBody` method with its own un-dashed-line recognition pass.

The typed layer got `EventSequenceStep` — a sealed hierarchy covering `EventStep`, `Circuit` (logic circuits of events), `Nested`, `Repetition`, and `AbsenceTimeout`. All five exist in the tree even though only the first two compile to DRL right now. Deciding early that the tree is comprehensive and that the compiler's limits are its own concern, not the tree's, was the right call. When the Drools sequencing feature lands, we extend the compiler. The tree requires no changes.

Extending a sealed interface in Java 21 is expensive in a different way from what I expected. It's not the new permits that cost — the compiler catches every exhaustive switch immediately. It's the number of switches. `ConditionItem` is pattern-matched in `FiringAnalysis`, `ScopeWalker`, `RuleEvaluator`, `BoundaryExampleGenerator`, `RuleValidation`, `DrlPlanner`, and four test helpers. Adding `ConditionItem.Sequence` required updating all of them. Same for `Clause.DefinitionRef`. The exhaustiveness enforcement is exactly what you want from sealed interfaces; it's just that you should go in with eyes open about the blast radius.

---

## The DRL approximation

The Drools sequencing feature — a proper syntax for multi-step event circuits — isn't released yet. So the compilation uses the temporal-operator approximation described in D17: chain `after[0ms, Nms]` constraints, anchor the window to the first event, emit `not EventType(this after $prev, this before $next)` for absence constraints.

For a two-step sequence with a window, the generated DRL looks like:

```drl
$seq0 : LoginFails()
$seq1 : Transfer(this after[0ms, 600000ms] $seq0)
```

For absence (`with no reset in between`):

```drl
$seq0 : LoginFails()
not Reset(this after $seq0, this before $seq1)
$seq1 : Transfer(this after $seq0)
```

Three of the four corpus firing tests (ESP-02, ESP-06, ESP-08) pass cleanly against real Drools KIE sessions in STREAM mode with a `SessionPseudoClock`. The fourth — testing that two events separated by 15 seconds don't satisfy a 10-second window — is where the approximation shows its limits. The `after[0ms, 10000ms]` constraint in the DRL doesn't prevent the rule from firing when the second event is inserted 15 seconds later. I documented this in the spec rather than papering over it: the lower bound (ordering) is enforced; the upper bound enforcement depends on Drools' event expiry policy, and with just the `@Timestamp` annotation and no explicit expiry the engine doesn't discard the first event. That's a known limitation of the approximation.

The code review caught a bug in `isLastEventStep` — the method that decides whether to apply the window constraint to a given step. It checked only for `EventSequenceStep.EventStep` successors, so a `Circuit` step after an `EventStep` would fool it into applying the window to the middle of the sequence instead of the last compiled pattern. Straightforward fix once spotted.

---

## Layered definitions

The other half of this sub-project is definitions that depend on other definitions. The existing `DefinitionRegistry.expand()` was a stub — it returned the definition's conditions as-is without recursing into any `Clause.DefinitionRef` nodes those conditions might contain. We fleshed it out: a DFS over the dependency graph with a `visiting` set to block cycles, substituting each `DefinitionRef` clause with the referenced definition's expanded conditions. If a cycle is detected, `expand()` returns null and callers emit a `CYCLIC_DEFINITION` diagnostic.

The withdrawal semantics follow from how the evaluator works: it evaluates from scratch on each call, so if a definition's conditions change (by rebuilding the registry), its conclusions change with them automatically. No truth-maintenance machinery needed for stage 1. Stage 2 — definitions that persist and expire over time, or react to other rules' effects — is explicitly not designed yet.

---

## What's next

The rule language is now a complete, testable pipeline from authored text to Drools DRL. The pending work is the upgrade path: when the Drools sequencing feature lands, the compilation rules for `Repetition`, `AbsenceTimeout`, and `Nested` sequences replace the `SEQUENCE_STEP_NOT_COMPILED` diagnostics they currently emit. The tree won't change. The spec already documents the semantic decisions (re-arming, contiguity, window scope, entity correlation) that the new compilation rules will need to honour.

There's also the pre-existing boundary-example failure — a regression from #1023 that affects the in-process evaluator's ability to find satisfiable worlds for simple comparison rules. It's not anything this sub-project introduced, but it's visible in the test suite and needs investigation before the boundary tooling can be extended to cover sequence rules.
