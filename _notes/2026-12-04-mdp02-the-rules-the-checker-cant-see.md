---
layout: post
title: "The Rules the Checker Can't See"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [rule-language, nlp, verification, construction-rules]
series: issue-1015-nl-compositional-layer
---

# The Rules the Checker Can't See

The clause checker accepts a statement when exactly one reading type-checks against the data model. That's a necessary condition, but it's not sufficient. Experiment round 11 showed about ten structural rules that the checker can't enforce because they operate on information the tree doesn't carry — the original text's sentence form, the direction a verb was used in, whether coordinated nouns make a trailing modifier ambiguous. We ported them.

## Two enforcement layers

The interesting discovery was that construction rules split cleanly into two layers, and the split matters for performance.

![Verification pipeline layers](images/2026-12-04-verification-layers.svg)

**Text-level checks run before any tree is built.** A question mark at the end of the input, a command verb at the start, `has departed` where the model has no "departed" property — these are all rejectable from the raw text. We built `StatementFormCheck` for this layer. It runs first in the pipeline and short-circuits: if the text is a question, there's no point parsing it into a clause tree just to reject it later.

**Tree-level checks run on the accepted reading.** Direction verification — does the `RelationId` owner match the thing it's used on? — needs the parsed tree and the root type. So does cross-clause name consistency, where two `NameType` declarations for the same name with different types is a contradiction. These sit in the expanded `ConstructionRules`, which now takes a `rootType` parameter alongside the tree and model.

## The direction rule

This one forced a design decision. The safety rules say a relation verb has a direction: `employs` means Customer→Employee, not the reverse. But in the tree, `RelationId(Customer, "invoices")` is the same whether the checker matched it forward or via the inverse. The tree doesn't carry which verb word triggered the match.

We went strict: `RelationId.owner()` must equal the resolved type of the owner `Thing`. If the checker builds a tree where Customer's `invoices` relation is applied to an Invoice thing, that's a direction violation — even though an inverse relation structurally connects them. The rationale: the checker should produce trees that match the linguistic direction, not just any direction that happens to type-check.

## Wiring ItemChecker

`StatementMatcher` had been constructing an `ItemChecker` and never calling it — a vestige of the spec that hadn't been wired in. The matcher was calling `clauseChecker.check()` directly for every tier, which meant multi-line items from the SPLIT pre-pass stage were checked line by line without cross-line context.

The fix routes both strict and schema tiers through `ItemChecker`. For strict, it wraps the text as a single-line item. For schema, the prepass candidates go through as a group. The accumulated clause trees now flow into `VerificationPipeline` as `itemContext` — which had been `List.of()` since the pipeline was written.

This matters because `NoInventedThingsCheck` and `ConsistencyCheck` both use item context. A definite reference in line 2 that was introduced in line 1 is valid — without context, it looks invented. A state assertion in line 2 that contradicts line 1 is caught — without context, each line passes independently.

## What the text layer catches

The text-level checks are blunt instruments, deliberately. They don't try to parse English — they look for surface patterns that are definitively not condition statements:

- Sentences ending with `?` or starting with question words
- Imperative verbs at the start (`find`, `show`, `list`) unless the word is a model word
- Conditionals and wishes (`if`, `unless`, `should`, `must`)
- Present perfect constructions (`has departed`, `has been suspended`) — these describe events, not conditions
- Coordinated noun phrases with ambiguous trailing modifiers (`an invoice and a payment over $1,000`)
- Text with no detectable verb — headline fragments and bare noun phrases

One known issue carried forward: the possessive+kind rule (FIX 2.3 from round 11) that wrongly accepted "Anna's dog is owned by Mark." That's a clause checker concern — the construction rules can't fix it because by the time the tree reaches verification, the wrong reading has already been selected. The blind attack set for the run-time matching sub-project will re-evaluate it.
