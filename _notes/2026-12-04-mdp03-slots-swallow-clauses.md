---
layout: post
title: "When a Slot Swallows a Clause"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [template-registry, nlp, matching, governance]
---

# When a Slot Swallows a Clause

The template matcher has a slot swallowing problem. A template like `I ${decision} this ${subject}` matches "I approve this design only if the tests pass" — decision is "approve", subject is "design only if the tests pass." Score: 1.0. The condition, which completely changes the meaning, is captured as part of the subject.

This came out of a probe we ran against the qhorus normative layer templates during the #1015 rule language work. Of 100 sentences, 17 matched wrongly. 14 of those scored 1.0. The pattern was always the same: a trailing free-text slot consumed tokens that belonged to a different clause — conditions, negations, retractions. "I approve this design, actually no I reject this design" matched as an approval. "Escalating to the security team is not needed" matched as an escalation.

The score couldn't distinguish these from correct matches. The adaptive tier made it worse: an out-of-enum value came back as a match at 0.9, and a negated sentence that the LLM misread as approval auto-registered a pattern that then matched other negated sentences at 1.0 with no fallback call.

## The keyword trap

The obvious fix looks like a guard word list — block "not", "never", "unless", "if", "but", "actually" from being captured into slots. I started down this path and was rightly challenged: keyword matching doesn't work for things that need context. The word "if" at the start of a slot might be valid content. The same word mid-capture signals a clause boundary. A list can't distinguish these cases.

## POS tags were already there

The fix turned out to be sitting in data we already had. The OpenNLP tokenizer annotates every token with a Universal Dependencies POS tag. When I looked at the POS tags on the failing sentences, the pattern was immediate:

- "only **if**/SCONJ the tests pass" — subordinating conjunction
- "**but**/CCONJ only under certain conditions" — coordinating conjunction
- "the security team **is**/AUX not needed" — finite verb after noun content

A slot crosses a clause boundary when, after capturing content, it hits a conjunction or a finite verb introducing a new predication. This is contextual — it uses syntactic information already on every token, and it's position-aware. A conjunction at position zero in a slot is content; mid-capture it's a boundary signal.

We spiked it. 14 sentences that should be rejected: zero wrong matches. 9 sentences that should match: zero missed. The "because" case was the interesting one — "I approve this design because it looks good" produces two alignments from `matchAllComplete()`. One fills the rationale slot properly, one swallows "because" into the subject. The filter keeps only the structurally valid alignment.

![Complete-match flow](images/complete-match-flow.svg)

## What we built

Five additive changes, all opt-in via a new `NamespaceMatchConfig` on `TemplateNamespace`:

**Complete-match mode** skips the existing partial-match path entirely. It calls `matchAllComplete()` for exhaustive alignment, then runs the `ClauseBoundaryFilter` to reject slot-swallowing alignments. Valid matches come back as `Matched(complete=true, score=1.0)`. Invalid ones are `Unmatched`. No partial scores, no thresholds.

**Completeness flag** — `TemplateMatch.Matched` gains a `boolean complete` field. The existing 6-argument constructor defaults it to false, so every existing caller is unaffected.

**Critical-word equivalence table** — a `CriticalWordTable` loaded from a classpath properties file. Surface-form equivalences ("greater than" = "more than"), contractions ("isn't" = "is not"), and generated verb forms ("approve" → "approves", "approved"). Built and tested but not yet wired into the alignment algorithm — that's a follow-up.

**Adaptive tier guards** — `adaptiveFallback()` now validates extracted fields against `VariableConstraint` before returning a match. An enum value outside the allowed set returns `Unmatched`. Governance namespaces block auto-registration of learned patterns entirely.

The three config flags — `completeMatchMode`, `governance`, and `literalMode` — compose independently. A namespace can enable any combination.

## What it changes

For qhorus and any other governance namespace: the matcher stops accepting sentences that say the opposite of what the template expects. A conditional approval is not an approval. A negated escalation is not an escalation. The normative layer can now trust structural matches for its ledger records.

For the rule language: `matchAllComplete()` and the clause boundary filter are the same mechanism the clause checker uses. The critical-word table, once wired, gives the rule language surface-form equivalences without relying on lemmatisation — which mis-lemmatises about a third of inflected verb forms.

The adaptive tier constraint enforcement closes a hole where the LLM could return values outside the template's declared constraints and they'd be accepted at score 0.9. That should never have been possible.
