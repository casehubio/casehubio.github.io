---
layout: post
title: "One in Six"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, admission, safety, variations]
series: issue-1040-widen-automatic-admission
---

# One in Six

The rule language admits exact-statement entries automatically — one statement, literal values, mapped once to a canonical tree by a model. An error affects that statement only. But variations — patterns with typed slots that generalise across multiple phrasings — are a different proposition. A bad variation can silently accept a wrong meaning for any sentence that matches its pattern.

Round 8 put 28 learned variations through an adversarial probe: 316 attack statements, designed to trigger wrong accepts. Five of the 28 admitted a wrong meaning. Every one of them had passed all six existing admission checks.

The failures weren't exotic. A noun in the pattern gets dropped by the binding: `<owner> has a passenger whose category is <s>` renders as `a <s> customer`, and "passenger" vanishes. The rendering invents a pronoun: `is 40 cm tall` becomes `his height is 40`, and suddenly the dog's height is Mark's. A verb maps onto the wrong relation: `Mark owns a company` reads as `employer`. An indefinite thing lands in a date slot: `since a payment` creates an existential binding — some payment, untied to anyone, is older than 90 days.

The pattern across all five failures is the same: the check verifies the form of the variation (critical words preserved, origin matches, regression stable, mutations rejected) but never looks at what the binding *drops or adds* relative to the surface text.

## Seven checks that look at the binding

The round 8 adversarial report proposed seven additional checks, each targeting a specific class of binding failure.

Three are static — they examine the variation's structure without running any match:

**Literal preservation (g).** Every model lexicon word in the pattern — type word, property word, enum value — must appear in the binding template. "passenger" in the pattern but absent from the binding? Refused. The exception: a word that names the type of the property the tree uses. "company" names Company, and if the tree's relation targets Company, the word is doing its job.

**No invented words (i).** A binding template cannot introduce a pronoun, possessive, or article that doesn't appear in the pattern. If the pattern says `is 40 cm tall` and the binding says `his height is 40`, the "his" was invented. The pronoun-resolving layer works correctly when the writer wrote the pronoun — but it shouldn't be the variation that puts it there.

**Thing-count preservation (j).** The origin's tree must contain at least as many distinct things as the pattern has thing-typed slots. If the pattern has two thing slots but the tree collapses them into one — `The dog belongs to Mark` becoming a single Pet with its kind set to "dog" — the variation is hiding a structural error in the built-in layer.

Two are dynamic — they run the origin through the checker with modified inputs:

**Type substitution probe (h).** Replace each thing filler in the origin with every other type in the model. If swapping "flight" for "rental" changes which relation the tree uses (passengers → renter), the variation is owner-sensitive in a way the existing checks don't test.

**Extended mutations (k).** Three new mutation types that the existing probe doesn't cover: `the X` → `a X` in date slots (catches the definite-to-indefinite meaning change), `in` → `for` before durations (catches the aspect change between "at some point within" and "throughout"), and prepending an introduction of the same type (catches the indefinite merge).

Two are matcher-level changes — they improve correctness independently of variations:

**ASPECT critical-word class.** `for` before a duration unit (`30 days`, `6 months`) is now classified as aspect-changing, the same way `not` is negation-changing. A variation that includes `for` before a duration must have ASPECT in its critical-word class set.

**Date slot tightening.** A date slot filler must end in a date/time property phrase or be a definite thing. `since the customer's last payment date` — fine. `since a payment` — refused. The indefinite form creates an existential binding that changes the meaning of the entire clause.

## What the checks look like in practice

The checks live in `rule-language` as an `AdmissionCheckPipeline`. Static checks run first. If any fails, the expensive dynamic probes never run.

![Admission check pipeline](images/admission-check-pipeline.svg)

Each check returns a diagnostic that names the specific word or slot that caused the refusal — not just "failed check g" but "literal model word not preserved in binding: [status]".

The `Variation` type itself is new — a record in the zero-dep `rule-language-api` that captures the parsed structure of a variation: pattern elements, slot definitions, binding templates, shape reference, and origin sentence. The existing variation system stores patterns as plain strings. The structured representation makes the checks possible — they need to walk the pattern and binding, not parse text on every invocation. The checks, the parser, and the pipeline live in `rule-language`. The pipeline order is static first (g, i), then semi-static with the origin tree (j, d), then the expensive dynamic probes (h, k). A refusal at any point short-circuits the rest.

## The re-attack

Seven checks that pass in theory but fail under adversarial probing would be worse than no checks at all — they'd justify widening admission. A fresh blind probe is the only honest test.

The adversary saw the model schema and the admitted variations. It did not see the check implementations. It produced 316 attack statements against the billing model — the same corpus size as round 8, with the same mix of controls and targeted exploits: cross-type state words, reversed ownership, indefinite things in date slots, modifier injection, aspect confusion, compound clauses.

The result: 15 wrong-accepts. Every one of them is a pre-existing behaviour in the base checker. None were introduced by variations.

Nine are cross-type state binding. "The customer is overdue" gives `Invoice.status = OVERDUE` — the checker finds the enum value on Invoice and applies it, even though the statement names a customer. Three are phantom ownership: "the invoice has a customer" materialises a relation that Invoice does not declare. The remaining three are edge cases in filter handling and backward navigation.

Round 8 found 36 wrong-accepts from 316 statements, all variation-induced. The blind probe found 15, all pre-existing. The admission checks close the variation-specific attack surface. The residual wrong-accepts are in the checker's core matching logic — state words that bind to whichever type has them, relations that materialise from the model's type graph without checking ownership. Those need separate fixes, not more admission checks.
