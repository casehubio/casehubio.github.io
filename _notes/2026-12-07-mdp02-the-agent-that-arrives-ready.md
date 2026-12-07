---
layout: post
title: "The Agent That Arrives Ready"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, seeding, cold-start, affinity, caps]
series: issue-1254-cold-start-seeding
---

# The Agent That Arrives Ready

The synthetic graph generator landed yesterday. It takes a disposition profile and produces a populated cognitive graph — formative memories, graduated beliefs, crystallised behavioural attractors, an affect trajectory. Everything a disposition-only agent needs to not feel flat.

But nothing called it.

The generator was a library function. Every host application had to discover it existed, wire it into their agent creation path, and call it at the right time. Most didn't. The result: agents with rich disposition profiles and empty stores. The cognitive pipeline had material to work with from tick 1 — CAPS topology, drive derivation, curiosity channels — but the stores it reads from were blank. First impressions were hollow.

I wanted the generator to fire automatically. The agent arrives, its first tick detects empty stores, and by the time the pipeline runs it has something to work from. Zero host changes. Zero awareness required.

## The SPI Split

The first question was where to put the trigger. `CognitionCoreFactory` builds the core, but it doesn't know which agents will use it — the core is agent-agnostic. The detection has to happen per-agent, on the first tick, where `agentId` and `tenantId` are known.

`CognitionCore.tick()` already maintains per-agent state via `AgentView` and a `ConcurrentHashMap<AgentKey, PerTickState>`. The cold-start check slots in before the main pipeline: a `Set<AgentKey>` tracks which agents have been checked. `ConcurrentHashMap.newKeySet()` with `add()` gives atomic dedup. If the add succeeds, this is a new agent — call the seeder. If it throws, remove from the set so the next tick retries.

The dependency direction mattered. `CognitionCore` lives in `cognition`, the generator in `memory-seeding`. Adding a compile dependency from cognition to memory-seeding would make an optional enrichment module mandatory. Instead: a `ColdStartSeeder` `@FunctionalInterface` in `cognition-api`, implemented by `CognitiveGraphColdStartSeeder` in memory-seeding as a CDI bean. The factory discovers it via `Instance<ColdStartSeeder>` — present on classpath, it seeds. Absent, nothing happens.

![Cold-start seeding flow in CognitionCore.tick()](images/cold-start-seeding-flow.svg)

One detail the review caught: the CDI bean was resolving its `Instance<EffectiveCognitiveDefaults>` eagerly in the constructor. An `@ApplicationScoped` bean's constructor runs once, early. If the defaults bean hasn't initialised yet, the seeder gets null permanently. The fix was to store the `Instance<T>` references and resolve lazily in `seed()`.

## Affinity Profiles

The generator already creates drive-seed goals — "Understand new things", "Be effective at what I do". Generic. Useful as baseline motivation, but they don't tell the agent what it cares about.

Issue #543 proposed affinity profiles: declared domain preferences in the cognitive profile YAML. We added the types — `AffinityProfile` with `SeededAffinity` entries (domain, subdomain, strength, optional content text) and `RewardProfile` with typed enums. They live inside `BehavioralDefaults` as a 6th field, following the grouped record pattern the rest of `CognitiveDefaults` uses.

```yaml
behavioralDefaults:
  affinityProfile:
    seeded:
      - domain: mastery-and-competence
        subdomain: intellectual-competence
        strength: 0.8
      - domain: creative-expression
        strength: 0.6
        content: "Express ideas through unconventional formats"
    rewardProfile:
      feedbackSpeed: FAST
      noveltyDemand: HIGH
      masterySatisfaction: HIGH
```

Jackson maps it automatically — no custom deserializer needed. The seeder creates supplementary GOAL nodes for each affinity above 0.3. When content text is provided, it uses that directly. Otherwise it derives text from the domain and subdomain: "Develop expertise in intellectual-competence" or "Explore and grow in creative-expression."

An agent with a bold/autonomous disposition now arrives with 4 drive goals (curiosity, competence, affiliation, autonomy — derived from axes) plus however many domain affinities its profile declares. The drive goals say what kind of agent it is. The affinity goals say what it's interested in.

## What Existing Content Means

The hardest design question was interaction with `BackstorySeeder`. An agent seeded from a curated biography already has rich content. The cold-start seeder must not overlay synthetic content on top.

The generator's original idempotency check looked for `provenance=cognitive-seeding` markers. That's too narrow — an agent with backstory content and no synthetic markers would get synthetic content added on top. We broadened the check: query for any experience memories for this agent. If the store has content — from any source — the seeder returns `ALREADY_SEEDED`. Cold-start seeding is the fallback for agents with nothing, not an enrichment layer for agents with something.

## What It Opens Up

An agent bootstrapped from a disposition profile and affinity YAML now has cognitive material from its first interaction. The curiosity system has goals to be curious about. The drive system has intensity baselines. The affect trajectory has history for the gut-feeling probe to read. The behavioural attractor space has crystallised patterns for the prompt renderer. None of this required authored content or a biography import.

The reward profile (`feedbackSpeed`, `noveltyDemand`, `masterySatisfaction`) is parsed and stored but not yet wired into the derivation engine. That's the follow-up — connecting it to `CuriosityConfig.categoryWeights` and `HabituationConfig` derivation so the agent's reward preferences shape how it explores and habituates. The types are in place; the wiring is deferred.
