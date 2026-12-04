---
layout: post
title: "Setup UI Meets the Goal Graph"
date: 2026-12-04
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [pages, goals, setup, ui, desiredstate]
---

# Setup UI Meets the Goal Graph

The credential form for connector setup was server-rendered HTML — a 160-line Java `StringBuilder` producing inline CSS, hand-rolled dot-and-connector sidebar, and a form. It worked, but it was a dead end. The form couldn't show resolution choices, couldn't adapt to different goal types, and had no connection to the goal graph that actually models the setup process.

We replaced it with a pages-rendered page using `<pages-status-step-list>` from `@casehubio/pages-primitives`. The Lit web component is bundled via esbuild into a single static JS resource (570KB, 131KB gzipped with the full Lit runtime) and served from `META-INF/resources/`. The HTML page embeds the goal data as JSON and a thin inline script maps backend status values to the component's visual variants.

![Setup status architecture — before and after](images/setup-status-flow.svg)

The interesting part wasn't the component swap — it was what the component revealed about the data layer.

## What the Numbrrs Form Showed

Numbrrs is the simplest connector: two goals (enter credentials, ready), no dependencies. The pages component rendered it cleanly — blue active dot on "Enter credentials", gray pending dot on "numbrrs ready", connector line between them, credential form in the main card. Straightforward.

## What the Signal Form Exposed

Signal has four goals: sms provider → credentials → setup → ready. When we opened the Signal form, it showed the SMS capability requirement as a red blocked dot with provider cards for Numbrrs and Twilio. No way to enter a phone number manually. No way to select a number from an already-configured provider. Just "set up one of these providers first."

That's wrong. Signal needs a phone number that can receive SMS for verification. There are three ways to get one: type in a number you already own, pick from a configured provider's number list via `NumberInfo.listNumbers()`, or set up a new provider. The form was showing one path and blocking on it.

## The Gap: `connectorSetupStatus()` Doesn't Use the Goal Graph

The root cause turned out to be architectural. `connectorSetupStatus()` — the MCP tool that feeds the UI — builds its own ad-hoc goal chain by scanning the manifest's `requires` and checking provider status. It doesn't use `GoalRegistry`, `GoalResolver`, or any of the goal infrastructure in `casehub-desiredstate`.

Meanwhile, the desiredstate repo already has everything needed: `GoalResolver` (unified planner — backward chaining is just GOAP with default cost), `GoalDefinition` with `#@provides`/`#@requires` annotations, `GoalDiscovery` for classpath scanning, and as of today, `GoalRegistry.resolutionCandidates()` — an API that returns all goals providing a capability with their availability status.

The manifest's `requires: [{capability: sms, sub: [receive]}]` is a connector-level declaration that creates a binary blocker. But the real dependency is goal-level: the `signal-registered` goal needs `sms/receive` for its `wait-for-sms` step. If you model the phone number acquisition as separate goals — `signal-phone-manual` and `signal-phone-from-provider`, each `#@provides(signal-number)` — the resolution candidates API surfaces both paths. Manual entry has no prerequisites. Provider selection requires `sms/receive`. The user sees choices, not a wall.

## What Comes Next

The UI integration is landed. The next piece is wiring `connectorSetupStatus()` to the actual goal graph via `resolutionCandidates()`, writing Signal's phone number goals as the reference implementation, and removing `requires` from the manifest in favour of goal-level dependencies. That work also uncovered that `BackwardChainingGoalPlanner` was still a separate class from `GoapGoalPlanner` — both have now been unified into `GoalResolver` where cost defaults to 1.0 for unannotated goals.

This is the first real goal-based setup implementation. What we learn here becomes the convention for every connector and, eventually, for casehub-ops infrastructure provisioning too. The pattern — multiple goals providing the same capability, GOAP cost metadata for automated selection, resolution candidates for interactive selection — is general enough to handle k8s cluster provisioning the same way it handles phone number acquisition.
