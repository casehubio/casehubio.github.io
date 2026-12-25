---
layout: post
title: "The roadmap that earns its name"
date: 2026-12-25
entry_type: article
subtype: technical
projects: [casehubio/devtown]
tags: [casehub, audit, roadmap, platform-adoption, architecture]
---

# The roadmap that earns its name

A platform that's been building for eight months across 31 repos accumulates capabilities faster than any single application can consume them. DevTown has 40 SPI implementations wired into the CaseHub foundation. That sounds like deep integration — until you count the capabilities it doesn't use. The number is closer to 60.

DevTown consumes maybe 40% of what the platform offers. That's not a failure of adoption. It's the natural consequence of a foundation that evolves faster than its consumers can track.

![Platform capability gap](diagrams/capability-gap.svg)

The question isn't "why aren't we using everything?" — it's "which of the 60% actually matters for PR review, and which is architecture tourism?"

## The velocity gap

Over the last three months, the platform moved at a pace that makes the gap visible.

![Activity heatmap](diagrams/activity-heatmap.svg)

Neocortex: 2,306 commits. Engine: 1,881. Platform: 1,519. DevTown: 142. The foundation is evolving 10–15× faster than the application consuming it. That's by design — foundation repos serve all eight application domains, so their velocity compounds across consumers. But it means the gap between "what exists" and "what devtown uses" widens every month unless someone deliberately closes it.

Three platform shifts in this window changed the landscape materially:

The **ChatModel migration** deleted 3,300 lines of custom vendor backend code from platform. Every LLM call across the platform now goes through LangChain4j's `ChatModel.chat()` — no custom agent subprocess, no bespoke streaming protocol. The benchmark showed 4.5× throughput improvement at 50 concurrent agents. DevTown partially migrated but left two classes referencing the old `AgentProvider` API — code that likely doesn't compile.

The **NLP/reflex pipeline** in platform ships a full intent normalisation engine with learning capabilities. Intents graduate through bands (candidate → promoted → confirmed) based on usage evidence. Per-user calibration. Multi-intent decomposition for compound commands. Politeness stripping. Governance act detection wired through qhorus. This isn't a research prototype — it's running in production for governance detection.

Agency shipped three **deliberation protocols** that compose with qhorus channels. `JudgmentProjection` implements quorum-based approval gates — M-of-N approval with configurable policy, escalation on timeout. `ConversationProjection` tracks multi-party convergence with common-ground analysis. `DecisionNarrativePipeline` generates human-readable explanations of routing decisions at two tiers — L1 heuristic (no LLM cost) and L2 optional synthesis.

JudgmentProjection is literally the PR approval workflow. It was built for the general case but maps one-to-one to devtown's domain.

## The funnel

Auditing 31 repos produces a wall of capabilities. The useful question is how to reduce it to a set of items someone can actually ship.

![Audit funnel](diagrams/audit-funnel.svg)

The funnel has four stages. Stage one is breadth — read the git logs, issues, blogs, and consumer guides across every repo. Stage two is inventory — catalogue the capabilities that look relevant. Stage three is the filter — separate practical from hand-wavy. Stage four is action — sequence the practical items into epics with gates.

The filter is where most roadmaps fail.

## Practical vs hand-wavy

A capability that exists in the platform and sounds useful in a capability catalog is not necessarily worth adopting. The filter is three questions.

![Practical filter](diagrams/practical-filter.svg)

"Does it solve a problem we actually have?" is the question that kills the most items. `CapabilitySpecializationStore` — "a Java expert can handle a Kotlin review" — sounds compelling in a brief. But it requires maintaining a cross-vocabulary subsumption ontology, and devtown doesn't have multiple language-specific reviewer vocabularies. It solves a problem that doesn't exist here.

"Would adoption require research?" catches the items where the mechanism exists but the integration path isn't obvious. CBR plan adaptation for merge queue batching is a real neocortex capability — but merge batching is already deterministic in devtown. You'd need to demonstrate that historical pattern matching outperforms the current algorithm. That's a research question, not an engineering task.

The 12 items that failed the filter didn't go in the bin. They're parked with explicit unpark criteria — specific conditions under which they'd become practical. "Instrument current decline rates — if >5% of routing decisions result in declines, BehavioralSignalStore is worth it." That's a gate, not a maybe.

What survived: 25 items across backend intelligence, frontend components, and infrastructure integration. All have a known mechanism, a clear integration path, and a problem they solve that devtown actually has.

## The shape of the roadmap

Five epics, sequenced by dependency.

![Epic dependencies](diagrams/epic-dependencies.svg)

Foundation repair comes first because two classes don't compile and three doc references are stale. This isn't optional and it isn't interesting — it's the cost of falling behind a moving platform.

The two interesting tracks run in parallel after that. The backend track (#299 → #300 → #302) builds declarative review intelligence — JudgmentProjection for approval gates, Decision Narrative L1 for routing explanations, IntentNormaliser for review command parsing, then wires it all to mosaic components and the pages grid layout system. The operations track (#301) makes merge operations safer with confirmation gates and replaces ad-hoc GitHub token management with platform OAuth.

The critical architectural choice: decision narratives use L1 heuristic accumulation, not L2 LLM synthesis. L1 accumulates `DecisionSignal` records (routing decision, CBR retrieval, trust assessment) and formats them as structured text. No LLM call, no latency, no cost uncertainty. L2 is parked until someone demonstrates that L1 output is unreadable — which I doubt, given that the signals are already structured.

## What a roadmap actually is

Most roadmaps are wish lists with dates. The ones that land share three properties.

Every item passes a filter that's harsher than "would this be nice." The filter asks whether you have the problem, not whether the solution is elegant. Elegant solutions to problems you don't have are the most expensive kind of technical debt — they're maintained forever because someone thought they might matter someday.

Every item has a gate, not a deadline. "Reviewer selection has an audit trail" is verifiable. "Q2 2027" is a calendar entry that tells you nothing about whether the work was useful.

Every parked item has an unpark criterion. "BehavioralSignalStore — if decline rate exceeds 5%" is a condition you can measure. "BehavioralSignalStore — when we have time" means never, and you should have the honesty to say so.

The gap between devtown and the platform will widen again. It always does when a foundation serves multiple consumers. The audit's value isn't in closing the gap completely — it's in knowing which part of the gap matters, and having the discipline to leave the rest alone.
