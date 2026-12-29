---
layout: post
title: "Seven Ways a Voice Command Could Skip the Safety Check"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [interceptor-chain, voice, security, governance]
series: issue-082-voice-trading-reflex-playbook
---

# Seven Ways a Voice Command Could Skip the Safety Check

We built the interceptor chain two sessions ago — a priority-ordered pipeline
where each interceptor can resolve, gate, reject, or pass through a voice
command before it reaches the LLM. The design was sound. The implementation
had seven holes.

![Interceptor chain before and after](images/2026-12-29-interceptor-chain-hardening.svg)

## The holes

**1–2. Confirmation re-evaluation was incomplete.** When a user says "yes" to
confirm a gated command, `tryConfirmPending` re-evaluates the chain with
`gateConfirmed=true`. It only checked for `Execute` — a second `Gate` from a
different interceptor fell through to "Confirmed." without storing the new
gate. A `Reject` was also silently swallowed. Now all terminal types are
handled: Gate stores a new PendingGate for chained confirmation, Reject
speaks the rejection reason, Execute proceeds as before.

**3. Endpoint detection bypassed everything.** The polling loop's endpoint
detection path — where continuous listening detects a pause and processes the
utterance — went straight to `executeUserTurn` without calling
`tryConfirmPending` or `tryIntercept`. A voice command spoken naturally (no
push-to-talk) skipped the entire interceptor chain. The fix adds both guards
before the LLM path, with voice state transitioning back to LISTENING when
interception short-circuits the turn.

**4. Governance exceptions failed open.** `InterceptorChain.evaluate()` caught
all interceptor exceptions, logged at WARNING, and continued as PassThrough.
A faulty governance check silently permitted the operation it was supposed to
guard. `AgentInterceptor` now has `failOpen()` (default true for backward
compat). `GovernanceInterceptor` overrides to false. The chain's catch block
checks the flag — fail-closed interceptors produce Reject with the exception
message.

**5. ReflexInterceptor stopped too early on Ambiguous.** When namespace A
returned Ambiguous and namespace B returned Resolved, the split chain
(IntentResolutionInterceptor) found the resolution but ReflexInterceptor
didn't — it returned PassThrough immediately on Ambiguous without trying
remaining namespaces. Now both treat Ambiguous and Composed like Unresolved:
fall through to the next namespace.

**6. The severity ladder was upside down.** `GovernanceInterceptor` only gated
on `WARNING + INVESTIGATE`. `CRITICAL` severity — the highest — fell through
to Advise, a weaker response than WARNING. The fix: CRITICAL produces Reject,
WARNING with INVESTIGATE or ESCALATE produces Gate, everything else stays as
Advise.

**7. Execute was narration-only.** Both `tryIntercept` and `tryConfirmPending`
spoke "Executing halt-orders." but never actually dispatched the tool call.
The `ToolCall` record was captured and discarded. `ToolDispatcher` is a new
functional interface in agency-core. `SpeechSession` accepts an optional
dispatcher; when present, Execute results dispatch before narrating. A
throwing dispatcher is caught and logged — it never crashes the session.

## What holds it together

The interceptor chain's strength is its composition model — each interceptor
runs at a declared priority, sees the same context, and can terminate the
chain or enrich metadata for downstream interceptors. That model was correct
from the start. What was missing was completeness: every code path that
processes user input must run through the same guards, every terminal result
type must be handled, and failure modes must match the interceptor's safety
contract.

538 new lines, 29 removed, 12 files touched. Every fix has tests that fail
before the fix and pass after.
