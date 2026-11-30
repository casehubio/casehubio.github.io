---
layout: post
title: "The Hidden Cost of Thinking: Why Local Models Choked the Speech Pipeline"
date: 2026-11-30
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [speech, ollama, local-models, latency, qwen]
---

# The Hidden Cost of Thinking: Why Local Models Choked the Speech Pipeline

The speech demo runs on Claude by default. That means an API key, which
means anyone who wants to try the avatar needs a paid account. The spike
was straightforward: wire up Ollama as an alternative backend so the demo
runs on a local model at zero cost. The wiring took twenty minutes. The
interesting part was what happened when we tested it.

## The 58-second silence

Qwen 3.5 at 4B parameters looked like the right fit — small enough for
most developer laptops, large enough for structured instruction following.
We pointed the speech pipeline at it and the avatar went quiet.

Not crashed. Not erroring. Just thinking.

Qwen 3.5 has a "thinking mode" enabled by default. Before producing any
visible response, the model generates a chain-of-thought reasoning block
in a hidden `<think>...</think>` section — planning what to say, considering
alternatives, refining the answer. For a code review or a tricky prompt,
this improves output quality. For a real-time speech pipeline where the
user is waiting to hear the first syllable, it's catastrophic.

Average time to first token with thinking enabled: **58 seconds**. The
worst turn hit 82 seconds. A person asking "hello, who are you?" and
hearing nothing for over a minute will close the browser.

![Thinking mode TTFT comparison](images/thinking-mode-ttft.svg)

Disabling thinking (`think: false` in the Ollama API) dropped TTFT to
**429ms** — fast enough for a natural-feeling conversation. Same model,
same hardware, same prompt. The only difference: whether the model reasons
internally before it speaks.

## Tag accuracy held up

The speech demo asks the model to embed gesture and mood tags from a
performance vocabulary — `[gesture:nod]`, `[mood:happy]`, things like
that. These drive the avatar's body language and facial expressions.
Structured tag emission is exactly the kind of task where small models
fall down.

Qwen 3.5 at 4B managed 93% accuracy across 5 conversational turns.
Thirteen valid tags, one invalid (`[mood:neutral]` — which is a real mood
in the system but not one exposed to the LLM). That is worse than what
Haiku would produce, but workable for a demo.

The interesting comparison: Gemma 3 at the same parameter count scored 92%
tag accuracy with higher tag density (4.4 tags per turn vs 2.6), but cold
start TTFT hit 5 seconds and average settled at 1.4 seconds. Llama 3.2
at 3B was the weakest — 80% accuracy, 1.6 tags per turn, and a tendency
to invent `*action*` prose alongside the structured tags.

| Model | Avg TTFT | Accuracy | Tags/turn |
|-------|----------|----------|-----------|
| qwen3.5:4b | 429ms | 93% | 2.6 |
| gemma3:4b | 1,422ms | 92% | 4.4 |
| llama3.2 (3b) | 844ms | 80% | 1.6 |

## The blocker is in the platform

The wiring works: add `casehub-platform-agent-ollama` to the demo, drop
an `agent-config-ollama.yaml` profile config alongside the existing Claude
one, set `CASEHUB_AGENT_PROFILE=ollama` when launching. Claude stays the
default. Nothing changes for anyone who doesn't opt in.

But the Ollama backend uses the OpenAI-compatible API through the platform's
`AbstractOpenAiSdkBackend`, and that SDK has no way to pass Ollama's
`think: false` parameter. Without it, Qwen 3.5 reverts to 58-second
silences. Filed as [platform#1019](https://github.com/casehubio/platform/issues/1019) —
this isn't Ollama-specific either, since reasoning modes are now cross-vendor
(OpenAI's `reasoning_effort`, Anthropic's extended thinking). The platform
needs a backend-agnostic `reasoning` toggle that each backend translates
to its vendor-specific parameter.

Until that lands, the demo can't ship with Ollama. The wiring is on the
branch, ready to merge once the platform catches up.
