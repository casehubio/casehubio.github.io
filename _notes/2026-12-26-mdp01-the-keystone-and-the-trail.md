---
layout: post
title: "The Keystone and the Trail"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [module-extraction, cdi-free, cleanup, agentprovider, chatmodel]
---

# The Keystone and the Trail

A session with two faces. One was the work I came to do — extracting `template-registry-core` so the NLP matching engine can run without CDI. The other was the work that was already waiting — a trail of orphaned tests and dead code left behind by the `AgentProvider` to `ChatModel` migration, broken across fifteen modules but invisible until something tried to build them all.

## The Extraction

`template-registry` bundles the NLP matching engine — template compilation, candidate scoring, multi-language tokeniser dispatch — with Quarkus CDI wiring. That means `rule-language`, which depends on it transitively, drags in `quarkus-arc` even though `rule-language` itself is pure Java. This is the keystone extraction: freeing `template-registry-core` unblocks `rule-language` for standalone use as well.

The split was clean. Three classes moved to `-core`: `NlpTemplateRegistry` (the matching engine), `CompositeNlpTokenizerFactory` (the tokeniser delegator), and `TemplateSchemaEndpoint` (the MCP query endpoint). Seven tests followed. Two CDI classes stayed behind — `TemplateRegistryBeans` (the `@ApplicationScoped` producers) and `CorpusRegistrar` (the startup observer that loads corpus files from config paths). The CDI module now depends on `-core` and re-exports it transitively.

![template-registry extraction — before and after](images/2026-12-26-template-registry-extraction.svg)

The pattern is well-established in this repo — there are already 70+ `-core` modules — so the mechanical work was fast. The interesting part was confirming that `TemplateSchemaEndpoint` belongs in core despite using `@McpDomain` and `@PlatformQuery` annotations. Those live in `casehub-mcp-api`, which is itself annotation-only with zero framework dependencies. The annotations are metadata, not wiring.

## The Trail

When I ran `mvn install` to verify the extraction, the build broke — but not in `template-registry`. It broke in `agent-gate-core`, then in `yaml-step-runtime`, then in `platform`, then in modules I hadn't touched at all. The `AgentProvider` to `ChatModel` migration from earlier had deleted production classes — `GatedAgentProviderWrapper`, `GatedAgentSession`, `ClaudeAgentClient`, `RoutingAgentProvider`, `InputGuardrailDecorator` — but left their tests behind. Each module compiled in isolation because the tests referenced types that had existed when the module was last built. A full reactor build from clean revealed every one.

The cleanup uncovered a real bug along the way. `SessionLeakReaper` calls `close()` on leaked sessions to recover semaphore slots, but after the migration it no longer deregistered sessions from the registry. The old `GatedAgentSession.close()` used to self-deregister as a side effect. The new `AutoCloseable` sessions don't. Without explicit deregistration, a session that fails to close stays in the registry permanently — the reaper retries the close on every scan, logs the same warning forever, and the slot never comes back. Claude caught this during code review after the initial fix only covered the success path; the error path in the force-close branch had the same gap.

The other non-trivial fix was the `StreamingChatModel` Spring producer. The Quarkus side had a CDI producer for `AnthropicStreamingChatModel` in `ClaudeBeans`, but the Spring parity check (`spring-gen:verify`) flagged the drift. I added a Spring `@Bean` — but the first version put it in the same `@AutoConfiguration` class as the synchronous model. When `langchain4j-anthropic` isn't on the classpath, Spring tried to load the class, hit the missing type in the method body, and threw `NoClassDefFoundError` before `@ConditionalOnClass` could prevent it. Moving the producer to its own config class with `@ConditionalOnClass(name = "...")` at the class level — the string form, not the `.class` form — fixed it.

That split between class-level and method-level `@ConditionalOnClass` is the kind of thing you learn exactly once from a `ClassNotFoundException` in a Spring integration test.

## What It Opens

`template-registry-core` plus `intent-normaliser-core` (next in the queue) plus `rule-language` gives you an NLP toolkit — pattern matching, intent resolution, and rule evaluation — with no framework dependency at all. Usable from a plain `main()`, from a test harness, from a Spring Boot app that doesn't want Quarkus on its classpath. That's the goal of this extraction batch.
