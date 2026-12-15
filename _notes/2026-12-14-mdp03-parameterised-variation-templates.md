---
layout: post
title: "Teaching the Corpus to Generalise"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, variation-corpus, intent-normaliser, pattern-matching]
---

# Teaching the Corpus to Generalise

The confirmation feedback loop had a blind spot. When a user confirmed "Transfer £100 from account A to account B" as `transfer-funds`, the VariationCorpus stored that exact string. Next time someone said "Transfer £250 from C to D" — a structurally identical utterance with different parameter values — the corpus didn't recognise it. Every distinct combination of amounts and accounts needed its own confirmation. The system was learning instances, not patterns.

The fix is to store structural templates alongside literals. When a confirmed resolution carries `extractedFields` (the parameter name-to-value mappings from either the template engine or the LLM-ParameterResolver), we derive a template by replacing each field value with its slot name. "Transfer £100 from account A to account B" becomes `Transfer {amount} from {source} to {target}`. Both the literal and the template get registered — the literal for O(1) exact re-encounters, the template for generalisation to novel parameter values.

![Confirmation to template registration to resolution flow](images/parameterised-variation-flow.svg)

## The Representation Question

The interesting design decision was how to represent templates internally. A simple string pattern with `{slotName}` placeholders would work for storage, but matching needs more — it needs to know that `{amount}` should look like money, not like any arbitrary word.

The `rule-language-api` already has `PatternElement` — a sealed interface with `Literal(word)` and `Slot(name, SlotType)` permits, used by the template engine for authored patterns. `SlotType` carries MONEY, NUMBER, DATE, DURATION, and unconstrained types like TEXT and ANY. Using it for learned templates means the matching algorithm can reject "Transfer the form to HR" because "the" isn't money — a check that pure positional matching can't make.

The zero-dependency constraint on `platform-api` shapes the API boundary: the `VariationCorpus` interface uses string-based types (template patterns as strings, slot types as string names), while the implementation in `variation-corpus` parses them into `PatternElement` lists with real `SlotType` validation. The constraint works in our favour — callers that don't support templates get default no-op methods and fall through to existing behaviour.

## Guards Against Over-Generalisation

A template that's too broad is worse than no template at all. Two guards prevent this:

**Fixed-word minimum.** A template must have at least two non-slot words. "Transfer {amount}" with one fixed word could match "Transfer denied" or "Transfer pending" — false positives that corrupt the corpus. "Transfer {amount} from {source} to {target}" has three fixed words (Transfer, from, to) and is specific enough to discriminate.

**Adjacent unconstrained slot rejection.** Two TEXT slots with no literal between them break the matching algorithm — the greedy left-to-right scan can't determine where one slot ends and the next begins. Templates like `{a} {b}` are rejected at registration time. If one of the adjacent slots has a constrained type (MONEY, NUMBER), the type validation provides the boundary, so `{amount} {target}` with amount typed as MONEY is fine.

## The Matching Algorithm

Template matching walks the input tokens left-to-right against the parsed `PatternElement` list. `Literal` elements must match exactly (case-insensitive). `Slot` elements consume tokens greedily until the next `Literal` matches or the input ends, then validate the consumed span against the slot's `SlotType`. If multiple templates match, the most specific one wins — measured by literal count. The whole thing sits behind `lookupWithTemplates()`, which tries the O(1) literal lookup first and only falls through to template matching on a miss.

The result type tells callers what happened. `VariationLookupResult` is a sealed interface: `LiteralMatch` carries just the canonical name, `TemplateMatch` carries the canonical name plus extracted field values. Downstream code — ReflexEvaluator, the confirmation flow, composition — works unchanged because the extracted fields feed directly into `IntentResolution.Resolved.extractedFields`.

## What This Opens Up

The practical effect: a single user confirmation now teaches the system to recognise an entire class of utterances. Confirm "Transfer £100 from savings to current" once, and "Transfer £50 from checking to joint" resolves mechanically on the next encounter. The learning loop moves from memorising phrases to learning structural patterns — which is what a human listener does naturally.

The persistence gap remains open — learned templates live in memory and are lost on restart. The JPA deployment path that persists literal variations needs extending to cover templates. That's a follow-up, not a blocker — the in-memory implementation proves the design, and the persistence mechanism is a straightforward extension of the existing `JpaVariationStore` pattern.
