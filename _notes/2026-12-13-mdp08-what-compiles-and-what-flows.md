---
layout: post
title: "What Compiles and What Flows"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, wiring, testing, signal-trace, determinism, host-path]
---

# What Compiles and What Flows

This entry looks back over two weeks of review work on the cognition pipeline (#1255). I am building a hidden-role social deduction game in the Traitors format. It needs incremental runs, save state and what-ifs. The goal for the pipeline is "real emergent cognitive behaviour… free of briefing and scripting".

The pipeline has many subsystems: appraisal, mood, regulation, a personality network, goals, hidden-role inference. Each existed and compiled. This part of the review asked a narrower question: does what one subsystem produces reach the subsystem that should read it?

A subsystem that exists and compiles is not the same as a signal that flows.

## The request

I asked for this: "I'd like you focus on all the wiring tasks, gaps, that things flow through the system. Short run harness. Avoid long runs."

Wiring is what constructs a component and what reads its output. A harness is a test that builds the whole pipeline and runs a short story through it.

Claude wrote `PipelineFlowTest`. A host, the application that embeds the pipeline, can assemble it two ways: through `CognitionCoreFactory`, from default beans in a container, or through `CognitivePipelineBuilder`, in code. The test uses both, with every subsystem on and a scripted model: a stand-in that returns fixed replies, so no language model is called.

It runs about twenty ticks for two agents (a tick is one cognitive step for one agent), including an insult, a betrayal and an accusation. On each path it checks that every capability the core reports as enabled is wired, and that an input has a downstream effect. It takes about two seconds.

A subagent reported that 14 of the test's cases failed on `main` before the fixes. A subagent is a separate Claude instance given one task by the main session, the one I talk to.

## What was not connected

Found in that pass, and now wired or fixed:

- Social inference, the module that infers hidden roles, was not wired in the factory.
- CAPS, the personality network, had no default engine. Without one from the host it never settled (ran to a stable state for a situation) and learned nothing from regulation. There is now a default in-memory engine.
- There was no default cognitive-goal orchestrator and no default bridge from goal emotions to mood.
- Memory hygiene did not read the shared retention configuration.
- `MentalModelLookup` had two default producers. One was removed.
- Proactive regulation and habit are now opt-in properties.

## Four guards

The harness shows that a signal arrives, not that its value is right. Claude then built four kinds of guard.

**`SignalTraceTest`** follows each signal from stage to stage through the per-tick journal, a record of what each stage did. It checks bounds, sign and conservation: what one stage emits is what the next receives. It checks that a factor is applied once, that a number missing from a model reply stays absent and is not read as 0.0, and that a neutral personality, every facet at the midpoint, gives every factor exactly 1.0. It checks isolation between agents and determinism: two runs give byte-identical traces. A subagent reported that 82 of its 98 cases failed when first written; the journal records it reads were new in the same commit. It found that CAPS settlement was never journalled, and that regulating an emotion could push mood, the slower background state, further negative.

**`CognitionBootTest`** boots the default beans in a real container with only the beans a host must provide, then runs three ticks. Ten more test classes boot again, each with one optional property switched. The same commit fixed two boot failures: a host without `inference-api` could not boot, and switching edge inference on failed the boot.

**`SignalCensusTest`** reads the source and lists every writer and reader. Anything written and never read, or read and never written, fails the test unless an allow-list gives a reason. It also fails when a pipeline class is neither constructed nor listed with a reason. It found three property keys that no code read, and `drive-intensity` nodes that have readers and no writer.

**Host-path siblings.** The 21 long-run scenarios built their pipeline by hand. Each now has a sibling that builds it the way a host does. Eleven expectations failed there. They were recorded as `@Disabled` findings; the expected numbers were not edited to match. The runs also found two defects. A tie was broken in an order that varies between JVMs, so a save-point digest differed from run to run. And an agent that was still ticking had its appraisal state evicted (dropped as idle).

Scenario S05 is about repetition. In my words: "A key LLM characteristic, we need to work against, is it's ok to repeat, has endless patience." S05 repeats one insult. Built by hand, the character habituates (responds less each time): the peak emotion at the 50th insult is below 0.02. On the first host-path run it was 0.4976. The host path switches on interaction dynamics, which tracks irritation and patience towards one partner. The hand-built scenario ran without it.

## Two fix batches

My instruction for the findings: "Fix everything please. All findings. TDD." TDD is test-driven development: write the test, see it fail, then make it pass.

Two batches followed. Among the defects fixed:

- A number missing from a model reply was read as 0.0 in several places. It now stays absent.
- Regulating an emotion now removes at most that emotion's own share of mood.
- Goals were proposed without reading the character's beliefs. Goal formation now reads them.
- Coping, which takes over when an emotion reaches a threshold, taught CAPS nothing. In one host-path stream there were 297 coping replies, and the regulation path that teaches CAPS ran 3 times. Coping now teaches CAPS once per episode.
- A coping shift reached mood before the felt emotion had registered. It now applies from the next tick.
- Two runs of character creation gave different results. They are now identical, and `DarwinInceptionTest.twoRunsProduceIdenticalConnectomes` is enabled.
- Two prompt literals named a theory or its author: "Frijda action tendency" and "SEC dimensions:". Both names are gone.

After batch 2 the main session ran the cognitive modules itself: `cognition` 2187 tests, `mindmap-intelligence` 871, `cognitive-index` 675, `cognition-longitudinal` 270 with 40 skipped (real-model and probe tests). There were 0 failures, and no `@Disabled` test is left in the cognitive modules.

Batch 2 also removed one personality term, and four derived values that nothing read. Today's third entry is about those removals.

## What this does not show

Everything above ran on a scripted model. No real-model run is part of this work. The two fail-first counts, 14 and 82, are subagent reports that the main session did not repeat. Only the cognitive modules were run, not the whole repository's test suite. The demo application, wacky-manor, was not recompiled against these changes.

Whether each fix is itself guarded by a test is a separate question. The next entry is about that.
