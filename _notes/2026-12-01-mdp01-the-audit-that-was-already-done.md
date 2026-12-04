---
layout: post
title: "The Audit That Was Already Done"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [execution-drivers, audit, verification, concurrency, virtual-threads]
---

# The Audit That Was Already Done

The repo audit filed six findings against the execution driver — per-run state leaking across concurrent executions, a routing index that never reset, a choreographed driver that spun without events, sequential dispatch where parallel was needed, and a composed agent that lost its parent's invoker and cancel chain.

I opened the issue, created the branch, offered to brainstorm the design. Then I checked `git log`. Every finding had already been fixed. A previous session had extracted `RunContext`, made the routing strategies stateless, moved the event queue, added concurrent dispatch, and wired invoker fallbacks. Six commits, all on main, all unchecked in the issue.

The work wasn't done, though. The acceptance criteria asked for regression tests that fail before the fix, a green build, and updated docs. The previous session had shipped the code and moved on.

## The ForkJoinPool That Couldn't See Quarkus

The first thing the build showed was a `ServiceConfigurationError` in `HivePatternAdapterWithEngineBackendTest`. The concurrent dispatch fix had used `CompletableFuture.supplyAsync()` with the default `ForkJoinPool.commonPool()` — which runs on pool threads that don't inherit Quarkus's classloader context. SmallRye's JTA context provider couldn't be found. The fix was straightforward: virtual threads via `Executors.newVirtualThreadPerTaskExecutor()`. They inherit the calling thread's context, so the classloader issue disappears.

![ForkJoinPool vs virtual threads for concurrent dispatch](images/concurrent-dispatch-fix.svg)

## The Invoker That Got Lost in Nesting

The more interesting gap was A25 — nested `ComposedAgent` execution. The commit message said "fix nested invoker propagation," but the code still created a fresh `defaultInvoker()` for the nested driver. If the outer driver had an `EngineAgentInvoker` (which handles `WorkerAgent` via the engine runtime), nested patterns lost that capability. And `RunContext` already had a parent field for cancel chain propagation, but `invokeComposed` never wired it — the parent was always null.

The fix intercepted `ComposedAgent` at the driver level instead of the invoker level. `AbstractExecutionDriver.invokeAgent` now checks for `ComposedAgent` before delegating to the invoker, creates a nested `OrchestratedDriver` with the outer driver's own invoker, and passes the current `RunContext` as the parent. Cancel propagation follows naturally — `RunContext.isCancelled()` walks up the parent chain.

![ComposedAgent cancel propagation via RunContext parent chain](images/composed-agent-cancel-chain.svg)

Two tests prove it works. The first verifies a custom invoker's `ExternalAgent` handler fires inside a nested composed execution — it wouldn't have, because the nested driver would have used `defaultInvoker()` which doesn't know about the custom handler. The second runs a 10,000-iteration inner loop, cancels the outer driver after 100ms, and asserts the inner loop stopped early. Without the parent chain, it would have run to completion.

## Eleven More Findings, Same Pattern

The second issue covered eleven findings across failure policies, degradation triggers, and execution results. Same pattern — implementation on main, verification needed. All eleven fixes checked out as correct. The concurrency fixes for `LatencyDegradationTrigger` and `DegradationAwareSummariser` were the kind you can only verify by reading the code — write-before-CAS ordering, volatile field sequencing. Not reliably testable, but the patterns are textbook correct.

The session's real output: three commits fixing gaps the previous session missed (ForkJoinPool classloader, invoker/cancel propagation, missing regression tests for auction round progression and cascade reversal), plus doc updates to match the code. The implementation was already there. What it needed was someone to run it, read it, and find what it missed.
