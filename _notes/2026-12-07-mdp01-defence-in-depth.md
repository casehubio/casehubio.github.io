---
layout: post
title: "The verifier catches what the parser lets through"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, nlp, verification, safety]
---

# The verifier catches what the parser lets through

The rule-language matcher reads schema-like English and produces a typed tree. The parser already enforces most of the round 11 safety rules — direction, attachment, possessive forms — during tree construction. So why does the verifier need to check them again?

Because the parser is not the only path to a tree.

The assembler, the pre-pass rewriter, the LLM variation seeder — each can produce trees that bypass the parser's guardrails. A direction check that only lives in the parser is a direction check that only works for statements the parser handled directly. The verifier runs on every tree, regardless of origin. That is the defence-in-depth argument: the parser catches it on the way in, the verifier catches it on the way out, and no tree reaches the type checker without passing both.

![Verification pipeline layers](images/verification-pipeline-layers.svg)

## What was ported

Round 11's experiment proved which safety rules catch wrong accepts on adversarial inputs. The experiment code had two categories — assembly-level rules (enforced during tree construction) and tree/text checks (enforced on the finished tree). We ported the remaining tree and text checks into the production `ConstructionRules` and `StatementFormCheck` classes.

Five checks, each with a specific failure it prevents:

**Change clause property ownership.** `Change(Thing, MemberId, ChangeKind, Value)` now verifies that the property belongs to the resolved thing type. Without this, "the invoice total drops below 500" with `rootType=Customer` would silently accept — the tree has a `Change` node referencing `Invoice.total` on a `Customer` thing, and nothing would flag the mismatch. The same check already existed for `State` clauses; `Change` was an omission.

**Aggregate value direction.** `Value.Aggregate` carries an owner and a relation — `sum(customer.invoices.total)` — and the owner must actually own that relation. The check walks into `Compare` and `Between` values to find aggregates and validates their direction. This catches a tree like "the sum of the invoice's invoices" where the aggregate navigates a relation that belongs to a different type.

**Between self-comparison.** `Between(value, low, high)` now rejects identical bounds. This is the same check `Compare` already had for identical left/right sides — a `between $x and $x` is always trivially true or trivially false, neither of which is what the author meant.

**Indefinite inside negation.** The spec says "an indefinite inside a negated subject stays inside the negation." In tree terms: if `Not(Exists(owner, relation))` introduces a type inside a negation scope, that same type should not appear as a free introduction outside the negation elsewhere in the item. The check collects types from `Exists` clauses, tracking whether each is inside a `Not`, then flags any type that appears on both sides.

**Verbless part after negation.** "The invoice is not overdue and paid" is ambiguous — is "paid" negated by "not"? The text check scans for coordination (`and`, `or`) after a negation word, then checks whether the part after the conjunction contains a verb. If it does not, the statement is rejected as ambiguous. "The invoice is not overdue and the customer is active" passes because both parts have their own verb.

## The structure that made it clean

The existing verification pipeline already had the right shape for these additions. `VerificationPipeline.verify()` calls four layers in order: statement form (text), conservation (text + tree), construction rules (tree), and semantic checks (tree + model). The new checks dropped into their natural layers — the verbless-after-negation check into `StatementFormCheck`, the tree-level checks into `ConstructionRules`, and the indefinite scope check alongside name consistency in the item-level section. No new classes, no new interfaces, no new wiring beyond one line in `VerificationPipeline`.

That is the advantage of a well-factored verification pipeline: five new checks, zero architectural changes.
