---
layout: post
title: "Nine Findings, One Architecture"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [quarkus, cdi, spring, annotations, deployment, architecture]
---

# Nine Findings, One Architecture

The audit epic surfaced something uncomfortable about agency's extension infrastructure: none of the four Quarkus deployment modules were actually discoverable as extensions. Zero `quarkus-extension.properties` files in the entire repo. The annotation processor had a `feature()` method and nothing else — three fully-implemented step classes sitting right there in the same package, never called. The CDI and Spring wiring classes had drifted apart with no guard, and seven `@ApplicationScoped` beans in agency-core had no Spring counterpart at all.

The kind of infrastructure that looks complete from a distance but falls apart the moment someone tries to use it.

## The Findings

Nine findings across three areas. The deployment module issues were straightforward — missing metadata, a phantom file exclusion in the pom (`AvatarSpeechProcessor.java` doesn't exist; the actual JDK 22 reference is `AvatarRecorder`), YAML discovery that silently skips anything from a JAR. But the annotation recorder was worse than expected.

Four bugs, all latent because the processor never called the steps:

1. The judge participates as a debater in every debate pattern — `buildDebate` includes all agents without filtering.
2. Every `AgentRef` is wired to `CompletableFuture.failedFuture()` — invoking any agent throws immediately.
3. `@Supervisor(routing = RoundRobinRouting.class)` extracts the class name and throws it away — strategy attributes are silently ignored.
4. `@Agent` without an explicit name produces label `""` — multiple unnamed agents all collide.

The CDI/Spring wiring drift was structural. `AgencyBeans` has ~35 producers; `AgencyAutoConfiguration` has ~33, mirrored by hand. The `CognitionAvatarAdapter` construction diverged significantly — CDI uses `CognitionCoreFactory` with about 10 parameters, Spring uses `CognitivePipelineBuilder` with 30. The Spring integration test excludes the auto-configuration class entirely.

## One Path

The design decision that ties it all together: every front end targets the canonical `PatternModel`. No front end constructs `ExecutionModel` directly.

![Canonical model convergence](images/564-canonical-path.svg)

The annotation recorder's four bugs all disappear when we delete it. `PatternDescriptorMapper` already maps annotations to `PatternModel` correctly — it filters the judge, it resolves names, it carries governance. `PatternModelCompiler` handles the rest. The recorder replacement is a net code deletion.

## What the Review Caught

Claude ran a 3-round adversarial review against the spec and caught an important gap: `PatternDescriptorMapper` didn't actually map strategy attributes — it passed `null` for routing, aggregation, and decomposition in `SharedPatternConfig`. Fixing the recorder bug by deleting the recorder only works if the mapper does the mapping. Without the review catching that gap, `@Supervisor(routing = RoundRobinRouting.class)` would still silently produce `FirstMatchRouting`.

The review also caught that serialising `PatternModel` as JSON through the Quarkus build/runtime boundary wouldn't work — `PatternModel` is a sealed interface hierarchy with no Jackson annotations. The fix: pass `PatternDescriptor` directly. It's a record of simple types, fully Quarkus-recordable as bytecode.

## What We Built

The recorder replacement was the centrepiece. 150 lines of per-pattern construction — eight switch arms, each building an `ExecutionModel` with its own bugs — replaced by 20 lines that delegate through the canonical path: `PatternDescriptorMapper.map()` → `PatternModelCompiler.compile()`.

![Recorder before and after](images/564-recorder-before-after.svg)

The mapper needed strategy attribute mapping (routing, aggregation, decomposition classes → canonical model variants), empty-name validation, governance pass-through, and debate-specific logic: when a judge is present, the mapper sets `JudgeConvergence` termination and excludes the judge from the routing candidate pool. That last one is a behavioural change — the old recorder kept judges as routing candidates, which makes no sense but is technically different.

Around that, the supporting fixes:

**CDI ambiguity.** `nullableFrom()` and `optionalFrom()` in `AgencyBeans` silently returned null/empty when CDI resolution was ambiguous. A consumer adding their own `CbrOutcomeWeights` bean would silently disable both — the original and the replacement. Now they throw `IllegalStateException`. Same fix in `EngineAdapterBeans`. The duplicate `NarrativeMemory` producer that would have triggered this went with it.

**Spring conditional matching.** `@ConditionalOnMissingBean` on default beans was keyed on concrete types (`DefaultCbrOutcomeWeights`) instead of SPI interfaces (`CbrOutcomeWeights`). A consumer registering their own `CbrOutcomeWeights` implementation would get a `NoUniqueBeanDefinitionException` instead of displacing the default.

**Extension metadata.** Four `quarkus-extension.properties` files, one per runtime module. A `FeatureBuildItem` for agentic-yaml. The phantom `AvatarSpeechProcessor.java` exclusion replaced with the real `AvatarConfigProcessor.java` — the avatar build steps extracted to their own file so the JDK 22 exclusion actually targets the right code.

**Topology NPE.** The hive and distributed topology recorders passed `null` to compilers that immediately wrap it in `HivePatternAdapter(agentProvider)` — startup NPE for any consumer with hive swarm YAML. First attempt used `BeanContainerBuildItem`, which created a cycle in the Quarkus build graph. The fix: `Arc.container().instance(AgentProvider.class).get()` at runtime. The recorder already runs at `RUNTIME_INIT`, so Arc is available.

**YAML discovery.** `discoverAndValidatePatterns` only handled `file:` URLs — YAML in dependency JARs was silently skipped. Added `jar:` URL support via `JarURLConnection`. Also added `.yml` fallback for cognition config (world, avatar, and prompt-optimisation already had it).

## What's Done Since

A second session closed the remaining gaps:

**Annotation processor wired.** `AgencyAnnotationsProcessor` now has three `@BuildStep` methods: `scanPatternAnnotations` (calls `PatternAnnotationStep.scan()` on the Jandex index), `validateGovernanceAnnotations` (calls `GovernanceAnnotationStep.scan()` for validation), and `compilePatterns` (uses the recorder at `STATIC_INIT` to compile each `PatternDescriptor` to an `ExecutionModel` synthetic bean via `PatternModelCompiler`). A new `PatternDescriptorBuildItem` carries descriptors between build steps. The recorder changed from `Supplier<ExecutionModel>` to `RuntimeValue<ExecutionModel>` to match the `SyntheticBeanBuildItem.runtimeValue()` API.

**CDI/Spring parity builder.** `CognitionAvatarAdapterBuilder` in agency-core eliminates the duplicated `EmergentGoalPromptSection` section-customizer wiring. Both `AgencyBeans` and `AgencyAutoConfiguration` now use the builder. Seven missing Spring beans added: `ModelPreferenceSignalProvider`, `LlmTriageHandler`, `SwarmCoordinationListenerBridge`, `SwarmOutcomeMetric`, `JudgmentProtocol`, `NegotiationProtocol`, `ConversationProtocol`. A source-parsing drift guard in `RepositoryHygieneTest` compares `@Produces` and `@Bean` method names to catch future divergence.

## What's Left

The package mismatch is bigger than the plan estimated: 184 files in `agentic-yaml` declare `io.casehub.agency.core.yaml.*` but live under `io/casehub/agency/agentic/yaml/`. An IntelliJ rename session, not a text-edit job (#597).

The Spring integration test still excludes `AgencyAutoConfiguration` — activating it requires mock beans for ~15 required dependencies (#598).
