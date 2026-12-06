---
layout: post
title: "Catching Broken Goal Chains Before They Bite"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [quarkus, build-time, validation, goal-graph, setup-wizard]
---

# Catching Broken Goal Chains Before They Bite

The setup wizard walks a user through configuring a connector — credentials, connectivity checks, provider selection. It builds a goal graph at runtime: Signal needs SMS receive capability, SMS receive needs a mobile provider, and so on. The chain resolves dynamically.

The problem: when something is missing from the classpath — a goal YAML that references a non-existent goal, or a capability requirement with no provider — the wizard just shows a blocked goal with no resolution path. No error, no explanation. The user is stuck and has no way to understand why.

We already had the machinery. `ConnectorLifecycleProcessor` runs during Quarkus augmentation and discovers all connector manifests at build time into a `ManifestBuildItem`. Goal YAMLs get discovered at runtime in `McpServerBeans`. The design was straightforward: bring goal discovery forward to build time, then cross-reference the two.

The interesting decision was severity. Not every missing provider is a bug. A connector declaring `requires: sms[receive]` might be on the classpath without its provider intentionally — the user plans to add Twilio later, or only uses that connector for other capabilities. Making that a build failure would force users to pull in every transitive provider.

But a named goal reference — `#@requires(signal-cli-running)` — is a concrete pointer. If the target doesn't exist, there's no alternative resolution path. It's always broken.

![Validation severity model](images/validation-severity.svg)

So we landed on a two-tier model. Hard errors that always fail the build: dangling named refs, duplicate goal names, cycles in named dependencies. Warnings by default for unresolvable capability requirements, promotable to errors via `casehub.goal-graph.validation=strict`.

The implementation splits cleanly. `GoalGraphValidator` is a pure static class — no CDI, no Quarkus, no IO. It takes a list of `GoalDefinition` and a list of `ConnectorManifest`, runs all four checks, and returns a `ValidationResult` with separate error and warning lists. Everything is directly unit-testable.

```java
var result = GoalGraphValidator.validate(goals, manifests);
// result.errors()   → always fail the build
// result.warnings() → warn by default, fail in strict mode
```

The build steps are thin wiring: `discoverGoals()` produces a `GoalBuildItem`, `validateGoalGraph()` consumes both build items and decides whether to fail or warn.

Claude caught a gap during review that I'd have missed. The build step was using `GoalDiscovery` for classpath scanning, which only handles `file:` protocol URLs. During Quarkus augmentation, goals packaged in dependency JARs arrive via `jar:` protocol — and were being silently skipped. The runtime code in `McpServerBeans` handles both protocols explicitly. We replicated that logic in the build step.

The capability matching rule deserves a mention because it's the same matching semantics used throughout the system: an unqualified provider (declaring `sms` with no sub-capabilities) satisfies any qualified requirement (like `sms[receive]`). A qualified provider must contain all required sub-capabilities. The validator reuses this rule rather than inventing a stricter one, so a valid runtime configuration won't produce build-time false positives.

What this opens up: the validation runs with the full application classpath at augmentation time, so it sees every connector and goal that will be present at runtime. A team that wants hard guarantees can set `strict` mode and know that every capability chain is complete before the app starts. For everyone else, the warnings surface what's missing without breaking their build.
