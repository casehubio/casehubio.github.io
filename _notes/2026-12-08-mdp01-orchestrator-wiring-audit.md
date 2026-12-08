---
layout: post
title: "The Wire That Went Nowhere"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, coherence, wiring, goals, audit]
---

# The Wire That Went Nowhere

The cognitive pipeline has grown to thirty subsystems, each with its own orchestrator, config, prompt section, and journal entry type. Everything wired through `CognitivePipelineBuilder`, registered via `CognitionCoreFactory`, ticked in `CognitionCore`, rendered in `promptSections()`. That's a lot of moving parts, and moving parts can come loose without anyone noticing — because the pipeline keeps running. No exception, no test failure, just a prompt section that renders nothing where it should render something.

That's what happened with `CognitiveGoalOrchestrator`.

## The invisible orchestrator

The progressive goal system — MindMap-backed goals that the consolidation scheduler recognises, decomposes, prioritises, and decays — was fully wired as a tick participant. It ran on every tick. It updated nodes in the GOAL subgraph. It tracked emotions via `GoalEmotionMoodBridge`. All good.

But `EmergentGoalPromptSection`, the prompt section that tells the agent what its current goals are, was constructed like this:

```java
sections.add(new EmergentGoalPromptSection(goals));
```

The one-argument constructor. The prompt section supports a three-argument form that accepts both the drive-based `GoalProposalOrchestrator` *and* the MindMap-backed `CognitiveGoalOrchestrator`. But `CognitionCore` never passed the second one. The progressive goals ticked, evolved, and decayed in a subgraph the agent never saw.

![Goal wiring before and after](images/2026-12-08-goal-wiring-gap.svg)

The fix is three lines: look up the participant, look up the config, pass both.

```java
var cogGoals = participant(CognitiveGoalOrchestrator.class);
sections.add(new EmergentGoalPromptSection(goals, cogGoals, cognitiveGoalConfig));
```

## The journal entry that existed but was never written

`CognitiveEntry.GoalDecided` was declared in `cognition-api` with `goalsFormed` and `goalsRevised` lists. The type existed in the sealed hierarchy. Nothing in `CognitionCore` ever constructed an instance.

Meanwhile, `GoalProposalTick.Changes` — the tick output carrying proposals, abandonments, and priority adjustments — was produced and immediately discarded. The core logged the counts at DEBUG and moved on.

Now the tick result feeds a journal entry. Formed goals are listed by name; abandonments and priority changes go into the revised list. The journal finally records what the goal system decided.

## What the audit didn't fix

The reviewer caught that I'd changed `safeRun()` to `safeCall()` for the narrative and strategy orchestrator ticks, claiming to preserve the return values. The return values were still unused at the call site — the lambda's return type changed from erased to visible, but nothing consumed it. Honest finding. I reverted the change. Enriching the `NarrativeUpdated` and `StrategyUpdated` journal records with tick data would require adding fields to the records in `cognition-api`, which is separate work.

## Why coherence audits matter

A system that grows by accretion needs periodic coherence checks. The features are there. The tests pass. The pipeline runs. But a wire that connects at one end and not the other is invisible to all three. The progressive goal system was doing real work — recognising goals from experience memories, decomposing them, tracking their lifecycle — and none of it reached the prompt. The agent didn't know about its own goals.

The pattern worth watching for: a component that is *wired* (registered, ticked, configured) but not *connected* (its output doesn't reach a consumer). Both ends need to be checked.
