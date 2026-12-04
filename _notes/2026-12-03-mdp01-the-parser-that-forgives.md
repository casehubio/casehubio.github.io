---
layout: post
title: "The Parser That Forgives"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [llm, parsing, tolerance, jackson, invoker]
---

# The Parser That Forgives

An LLM is not a serialiser. Ask it for JSON and you'll get JSON — usually.
Sometimes wrapped in markdown fences. Sometimes with a preamble paragraph
explaining what it's about to give you. Sometimes with an extra field the
prompt didn't ask for, or a confidence score of 85 instead of 0.85, or a
missing list that the model decided wasn't relevant this time.

We had `StructuredAgentInvoker` — a central utility with `stripFences()`,
`extractJson()`, and typed Jackson parsing — built exactly for this. The
problem was that eight call sites weren't using it. Each had grown its own
parsing: `indexOf` scans for `"agent"` keys, `jakarta.json` readers that
choke on fences, hand-rolled fence strippers that duplicate the shared
one line-for-line. And the invoker itself had gaps: it ignored
`InvocationComplete.isError()`, dropped metadata on failure, and used a
strict Jackson `ObjectMapper` that rejected unknown fields.

The result was a system where the LLM's response tolerance depended on
which code path happened to handle it. `DecisionNarrativeSummariser`
would fall back to a template every time the LLM wrapped its response in
` ```json ``` ` — which is most of the time. `LlmSelectedRouting` parsed
JSON with four nested `indexOf` calls that couldn't handle nested quotes.
`CollectiveReasoningAggregation` silently lost token metadata on parse
failure, so budget tracking underreported actual LLM consumption.

The fix was two things. First, harden the invoker:

- Check `isError()` on `InvocationComplete` and return `AgentError` with
  the captured metadata — not `Success` with garbage text
- Put metadata on `AgentError` (new two-arg constructor, one-arg preserved
  for backward compat) so callers can charge budget even when the
  invocation fails
- Configure Jackson with `FAIL_ON_UNKNOWN_PROPERTIES=false` — an LLM
  that returns `{"agent": "worker-1", "confidence": 0.95, "thinking": "..."}`
  should parse the fields we care about and ignore the rest

Second, migrate every ad-hoc site to use the invoker. `LlmSelectedRouting`
went from 40 lines of `indexOf` extraction to `invokeRaw()` returning a
`JsonNode`. `DecisionNarrativeSummariser` replaced its `jakarta.json`
reader with a typed `NarrativeResponse` record — fenced responses now
parse on the first try instead of falling back. `LlmDecomposition` dropped
its private `stripCodeFence()` entirely. `AgentText` in engine-adapter
went from manual stream collection to a one-line delegation.

![Parsing before and after](images/tolerant-invoker-before-after.svg)

The DTO side was the other half. `LlmObservation` threw
`IllegalArgumentException` when confidence was outside `[0.0, 1.0]`.
Reasonable for a programmer-constructed value. Not reasonable when the
value comes from an LLM that might return `85` instead of `0.85`. We
changed every LLM-facing record to clamp instead of throw, and to default
null lists to empty. The compact constructor for `LlmObservation` went
from:

```java
if (confidence < 0.0 || confidence > 1.0) {
    throw new IllegalArgumentException("confidence must be in [0.0, 1.0]");
}
evidence = List.copyOf(evidence);
```

to:

```java
confidence = Math.max(0.0, Math.min(1.0, confidence));
evidence = evidence != null ? List.copyOf(evidence) : List.of();
```

Same pattern across five records. The convention is now clear: LLM-facing
DTOs clamp and default. Engine-facing records (like `RecommendedAction`,
whose confidence is set by our code) keep the strict validation.

One finding turned out to be a non-bug. `LlmContentSummariser` in APPEND
mode passes the previous summary in the prompt and instructs the LLM to
append without modifying. The returned text replaces the stored summary.
That looks like it drops the previous content — but the LLM is expected
to include it in its response. Pre-pending ourselves would cause
duplication when the LLM follows the instruction. The right fix is better
prompts, not defensive code.

The whole thing was twelve commits, mostly mechanical. The interesting
part isn't the migration — it's the principle. When your system talks to
an LLM, the parsing boundary needs the same tolerance you'd give a
human-entered form field: strip whitespace, accept reasonable variations,
clamp ranges, ignore extras. The alternative is a system that works in
demos and fails in production, where the same model returns slightly
different formatting on every call.
