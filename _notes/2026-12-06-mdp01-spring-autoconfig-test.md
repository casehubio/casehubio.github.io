---
layout: post
title: "The Test That Proved Nothing"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [spring, auto-configuration, testing, integration-test]
---

# The Test That Proved Nothing

The Spring integration test module existed to verify that all the agency Spring modules compose into a working application. It had one problem: it excluded the auto-configuration entirely.

```java
@SpringBootApplication(excludeName = "io.casehub.agency.spring.AgencyAutoConfiguration")
```

The `contextLoads()` test passed, which proved the dependency tree was coherent — no classpath conflicts, no missing transitives. What it did not prove was that `AgencyAutoConfiguration` could actually create its 30+ beans in a Spring context. The auto-configuration was untested.

![Before/after: how the test gap was closed](images/2026-12-06-mdp01-spring-autoconfig-before-after.svg)

## What was actually needed

Removing the exclusion was one line. The real work was satisfying the auto-configuration's dependency graph — it needs 10 neocortex config records, 5 mocked SPIs, and a `RoutingPromptAssembler`. All 10 config records have `.defaults()` factory methods, so we used real instances rather than mocks. That matters: a mock config might mask a constructor NPE that a real instance would trigger.

The `TestMockConfiguration` splits into two halves: real defaults for configs, Mockito mocks for SPIs that need infrastructure behind them (`CbrRecordStore`, `ReflectionOrchestrator`, `AgentProvider`, `CrossTenantMessageStore`, `ChannelProjector`). The SPIs are mocks because testing their real behaviour isn't this module's job — it's enough that the auto-configuration can inject them and wire up without errors.

## The bug the test found immediately

First run, the context failed:

```
Cannot invoke "SummarisationPipelineFactory.create(...)" because "pipelineFactory" is null
```

`NarrativePipeline`'s constructor in neocortex changed — the fifth parameter is now a required `SummarisationPipelineFactory`, not the nullable it used to be. The auto-configuration was still passing `null`. This is exactly the kind of drift between a library API and its Spring wiring that an integration test should catch, and that the excluded test could never have caught.

The fix: add a `@ConditionalOnMissingBean` default for `SummarisationPipelineFactory` using `DefaultSummarisationPipelineFactory` (which CDI discovers via `@ApplicationScoped @DefaultBean`, but Spring can't), and inject it into the `narrativePipeline` method.

## What it verifies now

Four test methods cover the auto-configuration:

- **Bean presence** — 11 orchestrator and adapter beans exist (`MoodOrchestrator`, `DriveOrchestrator`, `CognitionAvatarAdapter`, etc.)
- **Default fallbacks** — `@ConditionalOnMissingBean` defaults are present when no consumer overrides them (`NoOpAttestationIntentWriter`, `NoOpThreadSummaryStore`, `HeuristicMessageSummariser`)
- **Routing beans** — 7 routing strategy and signal provider beans
- **Protocol beans** — 3 channel protocol beans (`JudgmentProtocol`, `NegotiationProtocol`, `ConversationProtocol`)

A separate test class proves that consumer-provided beans displace the defaults: provide a custom `AttestationIntentWriter`, confirm it's not the NoOp.

The test that proved nothing now proves 30+ beans wire correctly, `@ConditionalOnMissingBean` overrides work, and constructor signatures haven't drifted. One line removed, one real bug found, one gap closed.
