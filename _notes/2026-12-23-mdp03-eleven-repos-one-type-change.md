---
layout: post
title: "Eleven Repos, One Type Change"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [langchain4j, chatmodel, migration, architecture]
series: issue-1205-langchain4j-alignment
---

# Eleven Repos, One Type Change

Six months ago, an LLM confidently told us that LangChain4j's Anthropic client
didn't support caching. We built a custom vendor abstraction — `AgentProvider`,
per-vendor backend modules, `AgentSessionConfig`, a streaming event protocol —
to work around a limitation that didn't exist. That decision propagated through
every repo that touches an LLM. Undoing it means threading `ChatModel` through
all of them.

The first three sessions built the foundation: new types in platform, core
migration in agency, benchmark validation showing ChatModel is 4.5× faster
than the CLI backends. This session was the ripple — the same type change
applied to the remaining eight repos.

## The coupling surface problem

When you wrap a third-party library with your own abstraction, you create a
coupling surface. Every consumer depends on *your* type, not the library's.
If the abstraction turns out to be unnecessary, you can't just delete it.
You have to thread the library's type through every consumer. The size of the
fix is proportional to the coupling surface, not to the complexity of the
problem.

`AgentProvider` touched 11 repos and 41 production files in the remaining eight
alone. But the complexity wasn't in the individual changes — it was in
understanding the dependency order.

![Before and after: AgentProvider coupling surface vs direct ChatModel](images/2026-12-23-mdp03-coupling-surface.svg)

## The dependency chain that dictated the order

Engine's `WorkerAgentInvoker` sat in `engine/api` and took an `AgentProvider`.
SOC's LLM workers passed their `AgentProvider` straight through to it. So did
life's `LifeAgentProviderFactory`. Migrating SOC or life without first migrating
engine would have broken compilation.

The order fell out of the dependency graph:

1. **Engine/api bridge types** — `AgentInvocation`, `WorkerAgentInvoker`,
   `WorkerAgentResponse`. These were the coupling bottleneck. `AgentInvocation`
   used to wrap the streaming protocol into a synchronous result; now it wraps
   `ChatModel.chat()`. `WorkerAgentResponse` swapped `InvocationComplete` for
   `ChatResponse`.

2. **Downstream consumers** — once the bridge types accepted `ChatModel`,
   everything downstream was mechanical. SOC's three LLM workers: one-line
   parameter change each. Engine's 17 internal files: four patterns
   (Optional field, WorkerAgentInvoker consumer, CDI producer, YAML DSL
   threading), all mechanical.

3. **Independent repos** — fsitrading, clinical, drafthouse, neocortex could
   migrate in any order. Each had its own streaming-to-synchronous conversion.

## Every streaming pattern collapsed to one line

The old pattern appeared in every repo with minor variations:

```java
var events = agentProvider.invoke(config)
    .collect().asList().await().atMost(timeout);
var text = new StringBuilder();
for (var event : events) {
    if (event instanceof AgentEvent.TextDelta delta) {
        text.append(delta.text());
    } else if (event instanceof AgentEvent.InvocationComplete ic
               && ic.isError()) {
        throw new RuntimeException("error");
    }
}
String result = text.toString();
```

That became:

```java
String result = chatModel.chat(request).aiMessage().text();
```

The streaming protocol was an artefact of the CLI backends, which spawned
processes and read their stdout. ChatModel is synchronous — the complexity
of event collection, text assembly, and error flag checking simply vanishes.

## The repos that looked hard and weren't

The initial scan flagged engine (15 files) and life (7 files) as "needs design
thought." Both turned out to be mechanical.

Engine's complexity was breadth, not depth. Its `AgentProvider` threaded through
the YAML DSL converter pipeline — `YamlCaseHub` → `CaseDefinitionYamlMapper` →
`YamlCaseDefinitionConverter` → `AgentConverter` → `WorkerAgentInvoker`. Five
hops, each just passing the reference down. Changing the type at the top cascaded
through cleanly.

Life had two genuinely different patterns. `LifeAgentProviderFactory` returned
stub `AgentProvider` instances — anonymous inner classes returning canned JSON.
With ChatModel, that's a lambda: `request -> ChatResponse.builder().aiMessage(AiMessage.from("{\"ok\":true}")).build()`.
The other was `LifeCognitiveAgentService`, which used `AgentProvider.openSession()`
for multi-turn conversations. That mapped directly to `ChatMemorySession` — a type
we'd built in session two specifically for this.

## What's left

The production code path no longer references `AgentProvider`. But the interface
itself, the per-vendor backend modules (~3,300 lines), and the deprecated bridge
methods in `StructuredAgentInvoker` all still exist. Deleting them is blocked on
the decorator chain redesign (#1208) — the platform's guardrail and gating
decorators still wrap `AgentProvider.invoke()`, and that chain needs to be rebuilt
around ChatModel before the old code can go.

Two known gaps from the migration: timeout handling (ChatModel has no per-call
timeout, covered by #1207) and dynamic model selection (AML and clinical used
`config.withModel(name)` to route per-call, which doesn't map to ChatModel's
one-model-per-instance design). Neither blocks anything today, but they need
resolution before the platform ships.
