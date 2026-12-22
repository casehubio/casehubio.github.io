---
layout: post
title: "What the Model Is Actually Shown"
date: 2026-12-22
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognitive-tck, evaluation, prompts, sessions, llm]
---

# What the Model Is Actually Shown

The cognitive TCK has four entries. Each is a hand-written brief about one character at one moment, in two forms that differ in a single state, ending in a request for one fixed word.

On Haiku 5.5 a three-sentence brief gets the expected word 20 times in 20. The engine's own prompt, built from the character's history with no briefing, gets it 2 in 20. On the two larger models the engine's prompt gets 20 in 20 unaided, the same as the brief, and two cells at the ceiling compare nothing.

So the engine leaves out something the small model needs said, and four entries can't tell me what. I wanted that answered before writing any more of them.

## Thirty-four pieces, three said in words

Claude and I took the four briefs apart, sentence by sentence, and clause by clause where a sentence carried two things. For each piece we wrote down the construct it stands for, the engine classes that hold it, and what the engine's prompt says of it today.

![The 34 pieces of the four briefs, by what the engine does with each](images/2026-12-22-brief-against-engine.svg)

Only three of the 34 reach the model as words. Eight arrive as a number or a fragment: "For two days W has kept to the bench and has not really spoken with anyone" becomes `longest without contact 2 days`, tacked on after a drive level. Six more are stored and never printed.

The surprise was at the other end. Just three have no construct at all, a promise made to other people and an act put off for a quiet moment among them. The largest group, 14, is things the engine has a place for and the test never fills, because its scripted history and its stand-ins put no value there.

So the gap between a brief and the engine is mostly not missing psychology. It's values held and never worded, and a test rig that leaves places empty.

The map lives in each entry's file and the build checks it. A sentence with no item fails. So does an item naming an engine class that no longer exists, so a rename can't quietly orphan the audit.

It also showed me the entries are too big. The first stands on 13 separate things, and when it fails it can't tell me which.

## 71,894 tokens for two letters

Smaller cells mean smaller differences, and then everything else in front of the model starts to matter. The kit reached the model through the Claude Code command line, one process per call. I'd assumed that was as raw as it gets.

We measured it with a one-letter system prompt and a one-letter message. Through the command line the call was charged 71,894 input tokens. A direct call to the Messages API on Vertex AI was charged 9.

The two calls differ in account and model version too, so that isn't a comparison of models. It's the size of what an agent harness puts in front of your own text, which is its job. It also isn't constant: in stored calls from a few weeks earlier the added amount fits about 1,300 tokens. For the kit's own runs it was never recorded.

The stored results stand. A difference between two forms sent the same way is still due to the form. What I can't say is whether any of them would hold with the prompt alone, so the kit moves to a route that sends what it wrote and nothing else.

## A step is not a function of its message

The engine calls a model in far more places than the reply. Claude's first count was 28, but that was classes holding a session pipeline. Read one by one it's 26 classes with 28 sets of instructions, and seven more that reach a model another way.

Reading them turned up something neither of us was looking for. Compare how two steps open their session:

```java
// appraisal
pipeline.openSession("llm-appraisal-" + context.agentId(),
        AgentSessionInit.of(SYSTEM_PROMPT), ClearingPolicy.EVERY_CALL);

// emotion regulation
sessionPipeline.openSession("emotion-regulation-" + context.agentId(),
        AgentSessionInit.of(systemPrompt()));
```

`openSession` returns the live session under that key, and the default policy clears it only past a size limit. Appraisal starts from nothing on every call. Eleven other steps keep one session per character and never clear it, regulation, coping and goal formation among them.

![What a step's third call is sent with, for three kinds of step](images/2026-12-22-step-sessions.svg)

So a regulation request reaches the model with that character's earlier regulation calls still in the conversation, until the session has sat idle for five minutes. The same state gives the model different input depending on the clock. And the carried text sits in the pipeline, outside the engine's own state: a character restored from a save point starts with empty sessions while the original carries on with full ones.

Consolidation goes further. Every character's tasks go into one list and run on up to six sessions, named for the phase and not for the character:

```java
ParallelLlmExecutor.execute(pipeline, "consolidation", 6, SYSTEM_PROMPT, "drive-description", descTasks);
```

From the seventh task on, a session that has already described one character's drive, formation memories and all, describes another's. What a character may see is otherwise decided node by node, and this route walks past that. In a hidden-role game it's one player's private past in the room while another player's self-image is written.

Claude had told me earlier that calling the model directly would make the session question go away. After reading the code it took that back: a direct call is stateless only for the kit's own request.

I should be plain about the status of this. It's read from the code and hasn't been seen in a run, and none of the stored results are touched, because the kit's engine runs these inner steps on a stand-in. The first thing each fix needs is a test that shows the carry-over, or shows I've misread it.

One more thing fell out of the same reading. The instructions for the step that sorts what another person said into beliefs, desires and intentions carry a worked example, and two of its keys are `recognition-for-ac` and `build-wardenclyffe`. An engine that is meant to know nothing about anyone puts one real inventor's ambitions in front of the model on every one of those calls.

Before the kit gets a single new cell it gets a rule: a trial starts with no live session behind any step, checked by the input token count of each step's first call.
