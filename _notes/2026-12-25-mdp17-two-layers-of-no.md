---
layout: post
title: "Two Layers of No"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/fsitrading]
tags: [mifid-ii, compliance, confirmation-gates, ras, detection-quality, chatmodel]
---

# Two Layers of No

The fsitrading build was broken. Stale SNAPSHOT jars in the local Maven repo still referenced `io.casehub.api.spi.routing.WorkloadDataProvider` — a package that moved to `engine.routing` weeks ago. The source was updated, the jar wasn't. Three files in the engine's `runtime-core` were also missing `import java.time.Duration` after the ChatModel migration. We fixed the engine, rebuilt the SNAPSHOTs, and migrated fsitrading's pipeline summarisers from the old `Function<String, CompletionStage<String>>` provider pattern to direct `ChatModel` injection via the platform's `agent-router` module. Build green, 627 tests passing.

That was housekeeping. The real work was regulatory compliance gates.

## The confirmation decorator

MiFID II Article 17 requires human oversight for algorithmic trading. We already had `FsiActionRiskClassifier` gating high-risk actions — counterparty closes, full liquidations, positions exceeding 25% of portfolio — via WorkItem approval. That's layer one. But it only catches actions the classifier knows about. Anything that slips through executes autonomously.

Layer two: `@RequiresConfirmation` on `OrderExecutionService.submit()`. The platform's confirmation-generator annotation processor scans the Jandex index at compile time and generates a CDI `@Decorator` class — `ConfirmedOrderExecutionService` — that calls `ConfirmationInterceptorCore.requireConfirmation()` before delegating to the real implementation. `cancel()` and `status()` pass through untouched. Every trade goes through the gate.

![Defense in depth — two confirmation layers](images/confirmation-gate-layers.svg)

Getting the annotation processor to find the annotation took some digging. The processor loads Jandex indexes via its own classloader — `getClass().getClassLoader().getResources("META-INF/jandex.idx")` — which means it only sees jars listed in `annotationProcessorPaths`, not the project's compile dependencies. The api module needed a Jandex plugin added, and the api jar needed to be listed explicitly in the processor paths. The build log went from "loaded 3 Jandex indexes" (platform jars only) to "loaded 4 Jandex indexes" and the decorator appeared.

The `OperationConfirmationProvider` was a design detour. The spec called for routing through `OversightGateService`, but that API is non-blocking — it returns a `GatePending(gateId, reason)` and the engine handles the wait internally. `OperationConfirmationProvider.confirm()` is synchronous. We went with a `CompletableFuture`-based blocking pattern instead: `confirm()` creates a pending confirmation, blocks the calling thread on `future.get(timeout)`, and a REST endpoint (`POST /api/compliance/confirmations/{id}/approve`) completes the future. If nobody approves within five minutes, the trade is denied. Fail-closed by default — if no provider is wired, the platform's `NoOpOperationConfirmationProvider` throws `ConfirmationRequiredException(DENIED)`.

## Teaching the system to grade its own detections

The second stream was RAS detection quality tracking. MiFID II RTS 6 requires demonstrable detection accuracy — not just that you have a detection system, but that you're measuring how well it works.

The platform already had `OutcomeLedger` with `record()`, `recordMissed()`, and `ganglionStatistics()`. What was missing was the wiring from fsitrading's case lifecycle to that ledger.

`FsiDetectionOutcomeObserver` watches for cases opened by RAS situation detections. When a case closes, it classifies the outcome per situation type. Volatility spike with a position change? CONFIRMED — the detection caught something real. Volatility spike with no action and no adverse movement? NOISE — false positive. Everything ambiguous gets NEUTRAL, which is the conservative choice that doesn't inflate metrics in either direction.

![RAS detection quality feedback loop](images/ras-feedback-loop.svg)

The classification rules are intentionally deterministic. An LLM could make more nuanced judgments on edge cases, but regulators want a documented, repeatable methodology they can audit. Rule-based classification is explainable. The LLM can be layered on later as a second opinion — the `OutcomeClassification` enum doesn't care who decided.

Two REST endpoints close the loop: `POST /api/compliance/missed-detections` lets traders report events RAS should have caught but didn't, and `GET /api/compliance/detection-quality` returns per-ganglion precision, recall, and noise rate. Both wrap `OutcomeLedger` directly.

## What the platform already had

The striking thing about this session was how much was already there. `@RequiresConfirmation`, `ConfirmationDecoratorProcessor`, `NoOpOperationConfirmationProvider` — all built. `OutcomeLedger`, `MissedDetectionRecord`, `GanglionOutcomeStatistics.recall()` — all built. The fsitrading work was wiring, not framework building. That's what a mature platform should feel like — the application layer assembles capabilities rather than inventing them.
