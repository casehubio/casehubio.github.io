---
layout: post
title: "Two Namespaces, One Pipeline"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [adaptation, planning, namespace, goap, binding, capability]
---

# Two Namespaces, One Pipeline

CaseHub's adaptation pipeline sits at the boundary between two naming
systems. Bindings are case-level wiring points — the named slots in a
case definition that connect steps to executors. Capabilities are
domain-level abstractions — what a system can do, independent of how
any particular case wires it up. The same capability can be bound under
different names in different cases, and the binding name often differs
from the capability name for domain clarity.

The adaptation pipeline translates between these two namespaces at every
step: it reads plan state in binding names, translates to capability
names for strategy reasoning, then translates back to binding names when
applying the revised plan. The translation is bidirectional, and until
now, it was broken in several places.

![Namespace translation flow](images/2026-12-31-namespace-translation-flow.svg)

## What was actually wrong

The issue description flagged one problem: `buildCompletedSteps` and
`buildStepDescriptors` used the binding name where the capability name
belonged. A closer look revealed six distinct bugs in the namespace
translation:

The worst was in `buildCause`. When a step completes or fails, the
evaluator constructs an `AdaptationCause` to tell the strategy what
happened. The `StepCompleted` record has both a `stepId` and a
`capabilityName` field — but `buildCause` was passing the binding name
to both. The capability name was never resolved. For cases where binding
name equals capability name (common in simple cases, and in every test),
this is invisible. For cases where they differ — which is the entire
point of the binding indirection — strategies receive the wrong name.

The concrete impact showed up in `GoapRepairStrategy`. When a step
fails, GOAP blacklists it so the replanner avoids repeating the failure.
But GOAP actions are named by capability, not by binding. The blacklist
contained a binding name being compared against capability names — the
failed action slipped through and got re-planned.

![GOAP blacklist bug](images/2026-12-31-goap-blacklist-bug.svg)

`StepFailed` had a subtler problem: it had no `capabilityName` field at
all. Strategies that needed to know which capability failed had to use
`stepId` — which was a binding name. The LLM-based strategies
(`LlmRepairStrategy`, `ForwardReplanRevision`) were inserting this
binding name into LLM prompts labelled as the step name, while the
diagnostics lookup (which genuinely needs the binding name) happened to
work by accident.

On the output side, `resolveBindingName` fell back to using the
capability name verbatim when no binding existed for it. If an LLM
strategy hallucinated a capability name, the adaptation engine would
silently create a plan item with that phantom name as its binding —
undispatchable, unreachable, invisible until something downstream
failed.

## The dual-use tension

`PlanStepDescriptor` served double duty: as input to strategies (where
`id` holds a binding name) and as output from strategies (where `id`
holds a strategy-generated step ID). The two paths never cross at the
field level — `applyRevision` reads `id` from input descriptors as a
binding name and from revised plan descriptors as a step ID, and both
usages happen to be correct. But nothing in the type system enforces the
distinction. A developer reading `pending.id()` has to know from context
that it is a binding name.

We considered splitting `PlanStepDescriptor` into two types — one for
input, one for output. With three in-repo strategy implementations and
engine-internal blast radius, the type-safety benefit did not justify
the surface area. Instead, `PlanStepDescriptor` gained an explicit
nullable `bindingName` field. When constructed by `buildStepDescriptors`,
both `id` and `bindingName` are set to the binding name. When
constructed by strategies in `RevisedPlan`, `bindingName` is null.
`applyRevision` reads the unambiguous `bindingName` field from input
descriptors. If strategies move cross-repo via SPI, the two-type
approach becomes worth revisiting.

## The fix

Four record types changed: `CompletedStep.stepId` → `bindingName`.
`PlanStepDescriptor` gained `bindingName`. `AdaptationCause.StepCompleted.stepId`
→ `bindingName`. `AdaptationCause.StepFailed` gained `capabilityName`.

`buildCause` now resolves the capability name through the same
`resolveCapabilityName` path that `buildCompletedSteps` already used.
`resolveCapabilityName` was extended to handle `SubCaseTarget` — 
previously it only matched `CapabilityTarget`, falling back to the
binding name for sub-case bindings. `resolveBindingName` returns
`Optional` instead of falling back to the capability name — unknown
capabilities from revised plans are skipped with a warning instead of
creating phantom bindings.

The strategy call sites split cleanly: GOAP blacklists by
`capabilityName`. LLM prompts reference `capabilityName`. Diagnostic
lookups (`extractCritique`) use `bindingName`. Each consumer gets the
namespace it actually operates in.

Every existing test used binding name == capability name, so none of
these bugs were caught. The new tests set up definitions with explicit
binding-to-capability mappings — `do-analysis` bound to
`document-analysis` — so the namespace separation is verified.if "m"
