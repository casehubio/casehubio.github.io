---
layout: post
title: "Signals That Lie"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [casehub, signals, api-design, error-handling]
---

# Signals That Lie

The untyped `signal()` path has been lying to callers. A signal to a completed case — `COMPLETED`, `FAULTED`, `CANCELLED`, `COMPENSATED` — was silently dropped. The handler logged "Ignoring signal" at WARN level and returned null. The runtime returned void. The REST endpoint returned `SignalResultView(caseId, true)`. Every layer said "fine" when nothing happened.

The typed signal path, added later, already threw `SignalRejectedException` for terminal cases. The inconsistency meant callers who used `signal(caseId, path, value)` had no way to distinguish "applied" from "dropped on the floor," while callers using `signal(caseId, SignalType<T>, payload)` got an honest exception.

The fix aligns the untyped path with the typed one. `SignalReceivedEventHandler.resolveInstanceWithRetry()` now throws `SignalRejectedException` when `state.isTerminal()`. The exception propagates through the handler's catch blocks — which previously swallowed everything — and surfaces at the REST layer as a 409 Conflict via a new `SignalRejectedExceptionMapper`.

The interesting design question was whether to change `signal()`'s return type from `void` to a result object, or keep it void and throw. Changing the return type would have broken every implementation of `CaseHubRuntime` — the interface has five `signal()` overloads, each void, and downstream code depends on that contract. Throwing is consistent with the typed path and requires no interface change. The `SignalResultView.accepted` field, already on the REST response, only ever returns `true` now — on rejection, the exception mapper intercepts before the endpoint returns.

One subtlety: the handler drops signals for non-terminal non-active states too — `SUSPENDED`, `COMPENSATING`, `COMPENSATION_FAULTED`. Those stay as silent drops for now. A suspended case may resume, so a hard rejection is the wrong signal. That's a different problem with a different answer.
