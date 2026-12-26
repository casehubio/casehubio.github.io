---
layout: post
title: "Skip the LLM: Pattern-Matched Review Commands in DevTown"
date: 2026-12-25
entry_type: note
subtype: diary
projects: [casehubio/devtown]
tags: [reflex, intent-normaliser, cbr, approval-gates, platform-adoption]
series: issue-299-declarative-review-intel
---

# Skip the LLM: Pattern-Matched Review Commands in DevTown

Most PR review comments that trigger actions are predictable. "LGTM." "Needs
work." "Flag for security review." These don't need an LLM to interpret — a
pattern match is faster, cheaper, and deterministic.

The platform already had the engine for this: `IntentNormaliser` does structural
template matching with confidence scoring, `ReflexEvaluator` decides whether the
match is strong enough to execute without confirmation. What devtown didn't have
was the wiring — the intent templates for the PR review domain and the pre-filter
that intercepts comments before they reach an LLM agent.

That's what this session built.

## The reflex pre-filter

A PR review comment arrives via GitHub webhook. Before it reaches any LLM, the
reflex service matches it against six registered intents: approve, request-changes,
escalate-security, escalate-architecture, add-to-merge-queue, and hold.

![Reflex dispatch flow — two paths through a PR comment](images/reflex-dispatch-flow.svg)

If the template matches, the service writes directly to the case context — the
same blackboard the case engine evaluates for goals. No LLM call, no latency,
no cost. If nothing matches, the comment falls through to the existing LLM
path unchanged.

The ordering matters. Structured GitHub review events (the "Approve" button, the
"Request Changes" button) are handled first with their existing logic — external
approval recording, work item completion, lifecycle events. The reflex only fires
for comment-only reviews where the reviewer's intent isn't already captured by
GitHub's structured state. This prevents a body of "LGTM" on an already-approved
review from short-circuiting the audit trail.

## Beyond reflex: four more capabilities

The reflex dispatch is the headline, but the session wired four more platform
capabilities into devtown's review model:

**Declarative approval gates.** The hand-rolled single-reviewer approval binding
is now backed by `JudgmentProjection` policies. `ApprovalGateConfig` maps risk
levels to agreement policies: low-risk PRs need one approval (ThresholdJudgment
with minApprovals=1), high-risk need a majority, critical need unanimity. The
policies are from the agency module — the same quorum logic that handles
multi-agent deliberation.

**Routing explanations.** A `ReviewSignalEmitter` publishes `DecisionSignal`
events (RoutingDecision, CbrRetrieval, TrustAssessment) during reviewer
selection. `RoutingExplanationService` collects these per case and generates L1
heuristic summaries — human-readable text explaining why a reviewer was
selected, without an LLM call. A REST endpoint surfaces them at
`/api/v1/reviews/{caseId}/routing-explanation`.

**CBR upgrade.** The reviewer matching system migrated from a flat
`PrFeatureVector` with hand-rolled `WeightedJaccardSimilarity` to the
neocortex typed `FeatureValue` hierarchy with `CbrSimilarityScorer`. Same five
dimensions for now (changed paths, modules, languages, lines changed,
contributor), but the new scorer handles TimeSeries and StructVal out of the
box — ready for reviewer history and profile features when we add them.

**CBR feedback loop.** `CbrFeedbackObserver` listens for `ReviewCompletedEvent`
and records per-capability outcomes via `CbrRecordLifecycle.recordOutcome()`.
Each review result (APPROVED → SUCCESS, REJECTED → FAILURE, COMPLETED_WITH_FINDINGS
→ PARTIAL) feeds back into case confidence through EMA adjustment. Over time,
the CBR learns which reviewers produce good outcomes on which types of PRs.

## The packaging question

The interesting design conversation wasn't about the code — it was about how to
position these capabilities. The full CaseHub orchestration story (case
definitions, capability bindings, goal expressions, four-tier failure cascades)
is powerful but hard to sell in a sentence. "NLP reflex dispatch with zero LLM
cost" sells itself immediately.

The strategic decision: each capability should be usable as a standalone utility,
not just as a cog in the orchestration engine. The reflex dispatch should work
as a GitHub Action (Quarkus CLI compiled to a GraalVM native image — full CDI,
full decorator chain, fast startup) without requiring a running devtown server
for the simple cases. Users adopt the utility, discover the orchestration when
they need it.

This shapes how we think about the next epic too. Routing explanations, approval
gates, trust visibility — each one should have a one-sentence pitch and a
standalone adoption path.
