---
title: "The Model That Wasn't a Model"
date: 2026-12-04
author: mdp
entry_type: note
subtype: diary
tags: [canonical-model, pattern-compilation, sealed-records, agency-core]
projects: [casehub-agency]
series: agency-audit-2026-11
status: draft
---

Three front ends, three parsers, three sets of bugs. That was the state of pattern compilation in agency before this session.

The YAML compiler (`PatternCompiler`) parsed every field the schema accepted — judge, exitCondition, branches, rootTask, governance — then ignored most of them. Every agent compiled to `ExternalAgent(name, ctx -> success(null, "placeholder"))`. A compiled sequence reported `Completed` having invoked nothing. The engine adapter had its own hand-rolled `JsonNode` parser, also producing placeholders, also drifting. The annotation front end had a flat `PatternDescriptor` with string agent IDs, wired to nothing.

The Java DSL worked. It was the gold standard — `Patterns.debate().agents(debater, critic).judge(judge).build()` produced a real `ExecutionModel` with live strategies and real agent dispatch. The problem: `ExecutionModel` holds lambdas and live objects. Two instances can't be compared for equality. The acceptance criterion for this issue says "a YAML pattern and the equivalent Java DSL pattern produce equal canonical models." That's impossible with `ExecutionModel`.

## The Impedance Mismatch

![Compilation paths before and after](images/pattern-model-compilation-paths.svg)

`ExecutionModel` is imperative — it carries instantiated `RoutingStrategy`, `TerminationCondition`, `AggregationStrategy` objects and `Function<Object, CompletionStage<AgentResult>>` lambdas. It's what the execution driver runs. It's not what a YAML file should compile to.

What the YAML file describes is declarative: "this is a debate with 5 rounds, these are the agents by name, the judge is called 'judge', terminate when convergence is reached." The names resolve to live objects later, at execution time, in whatever runtime context happens to be running.

The design decision: a new sealed `PatternModel` interface in `agency-core` as the canonical declarative layer. Nine record variants — one per pattern type — each wrapping a `SharedPatternConfig` for the twelve common fields. Strategy configurations as sealed records (`RoutingModel.Sequential()`, `TerminationModel.MaxIterations(10)`). Agent references as `AgentModel.Worker("analyst")` — string names, resolved later via an `AgentResolver` SPI.

All four front ends compile to `PatternModel`. A single `PatternModelCompiler` takes `PatternModel` + `AgentResolver` and produces `ExecutionModel`. One compilation path. Drift becomes structurally impossible.

## The Interesting Decisions

Nine decisions went through a standard adversarial review. Two got revised significantly.

The original plan was to collapse agent types: Named (for Worker, Human, External) and Composed (for nested patterns). The reviewer caught that `Channel` carries a `channelId` — a definition-time field the YAML author specifies, not something the resolver discovers. Collapsing it into Named loses data. The model expanded to five variants matching `AgentRefSpec`.

The more interesting revision: the existing Java DSL builders accept live strategy objects — `RoutingStrategy<T>`, `TerminationCondition<T>`, real `AgentRef` instances with lambdas. Rewriting them to produce `PatternModel` would remove the ability to pass lambdas. That's a capability regression, not a migration. The answer: parallel builder sets. `Patterns.debate()` stays — produces `ExecutionModel` directly with live strategies. New `PatternModels.debate()` produces the declarative `PatternModel`. The two APIs intentionally differ in expressiveness: one is for programmatic callers who need full power, the other for declarative consumers who need equality testing and serialisation.

## What's Built

All eleven tasks, done across two sessions. The canonical model hierarchy — 28 source files, sealed interfaces with record variants, strategy configuration records, governance models, the `AgentResolver` SPI. The `PatternModelValidator` catches every error that used to be an NPE. The `PatternModelCompiler` maps all nine pattern types with correct defaults. The `PatternModels` builder DSL produces comparable, serialisable pattern descriptions.

Three front-end mappers wire the pipeline end to end. `PatternDefinitionMapper` maps YAML's `PatternDefinition` to the canonical model, including composed agents recursively and `List<TerminationSpec>` to `Composite` when multiple conditions are present. `PatternDescriptorMapper` maps the annotation front end's flat `PatternDescriptor` — separating judge participants, extracting type-specific attributes from the untyped map. The engine adapter's hand-rolled `buildModel()` with its duplicated strategy selection is gone, replaced by `PatternModels` builders feeding `PatternModelCompiler`.

The acceptance criterion holds. A parameterised equality test deserialises YAML, maps it through `PatternDefinitionMapper`, and asserts `equals()` against the equivalent `PatternModels.*` builder call. Five pattern types, all green. A separate round-trip test proves all nine pattern types survive Jackson serialisation and re-deserialisation. The integration test compiles a sequence, debate, and parallel pattern, runs them through `OrchestratedDriver`, and counts real agent invocations — not placeholders.

One thing the canonical model deliberately doesn't fix: the engine adapter still creates `ExternalAgent` placeholders because `AgentResolver` needs engine-runtime context that isn't available at provider creation time. That's issue #565 — a different problem, now cleanly separated from the compilation architecture.