---
layout: post
title: "Backward Chaining Meets the Browser"
date: 2026-12-05
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [goals, backward-chaining, resolution-candidates, setup, ui, desiredstate]
series: issue-403-wire-setup-status-goal-graph
---

# Backward Chaining Meets the Browser

[Previously](2026-12-04-mp01-setup-ui-meets-goal-graph.md), the setup UI exposed a gap: Signal's form showed "set up an SMS provider" as a binary blocker, with no way to enter a phone number manually or pick from an already-configured provider. The goal graph had the right model — multiple goals can provide the same capability, each with different prerequisites — but `connectorSetupStatus()` wasn't using it. It was scanning the connector registry ad-hoc instead of calling `GoalRegistry.resolutionCandidates()`.

## Two Goals, One Capability

The fix starts with two new YAML goal files. `signal-phone-manual` provides `signal-number` with no prerequisites — you type in a number you already own. `signal-phone-from-provider` also provides `signal-number` but requires `sms/receive` — it needs a configured SMS provider first. Both have priority values: manual at 10 (always available), from-provider at 5.

`signal-registered` now requires `capability: signal-number` instead of `capability: sms, sub: receive`. The dependency moved from the terminal goal to the resolution candidates — where it belongs. The manifest's `requires` block is gone entirely; goals own the dependencies.

The `resolutionCandidates("signal-number", evaluator)` API does the work. It walks each candidate's requirements, checks the evaluator, and returns availability plus unmet prerequisites. For `signal-phone-manual`: available, no unmet requirements. For `signal-phone-from-provider`: unavailable, `["sms/receive"]` unmet. The planner doesn't need to know about Numbrrs or Twilio — backward chaining resolves that layer.

## Wiring It Live

The refactored `connectorSetupStatus()` scans goals whose name starts with the connector ID and whose `provides` set is empty — these are the dependency chain nodes, not resolution candidates themselves. That filter matters: without it, `signal-phone-from-provider`'s `sms/receive` requirement leaked into the top-level goal chain as its own step, which was wrong. The candidate's prerequisites belong inside `resolutionCandidates()`, reflected in the `available` flag and `unmetRequires` list — not as separate goal nodes in the sidebar.

For the active goal content, each candidate carries its resolved providers: connectors from the registry that satisfy the unmet capabilities. `sms/receive` resolves to Numbrrs and Twilio. The sub-capability matching needed fixing — Twilio provides `sms/[send, receive]`, and joining all subs into `sms/send,receive` doesn't match `sms/receive`. Each sub needs checking individually.

## What the Browser Showed

The first time I opened the live app in Playwright, the resolution candidates weren't there. The goal registry was null at runtime — `GoalRuntimeBeans` wasn't being discovered because the `casehub-desiredstate-goal-runtime` jar had no Jandex index, so Quarkus Arc couldn't find the CDI beans. Even after adding the dependency and marking the beans as unremovable, `GoalDiscovery` only scans `file:` protocol URLs — when running from a packaged JAR, the goal YAML files are inside JARs on the classpath and use the `jar:` protocol. Silent failure. No goals discovered, no candidates, straight to the credentials form.

Three issues, each invisible from unit tests: missing Jandex index, Arc bean removal, JAR protocol handling. The kind of thing that only surfaces when you run the real app and look at what it actually renders.

## The UX Problem That Remains

The backend works. Backward chaining discovers `signal-number`, resolves candidates, matches providers. The interactive form submits. Provider links navigate with `returnTo` and redirect back after saving. Numbrrs shows READY after configuration.

But the composition is rough. When you click through from Signal to Numbrrs, the horizontal step list stretches two items across the full width. The vertical sidebar shows Numbrrs's own goals. The card says "required by signal setup." Three separate components, no cohesion. It needs a proper UX investigation — what does a setup wizard with dependency resolution actually look like? The data model supports it; the presentation doesn't do it justice yet.
