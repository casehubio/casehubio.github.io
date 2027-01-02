---
layout: post
title: "The Bean That Wasn't There"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [cdi, defaultbean, yaml-step-runtime, quarkus]
---

# The Bean That Wasn't There

When `StepPluginExecutor` landed in yaml-step-runtime, it brought `@ApplicationScoped` and `@Inject` for both `PluginRegistry` and `ServiceRegistry`. The executor worked fine in its own unit tests — they construct it directly with test implementations. But no CDI bean existed for `PluginRegistry` anywhere in platform.

The result: any Quarkus app that included yaml-step-runtime without providing its own `PluginRegistry` crashed at startup with `UnsatisfiedResolutionException`. Three connector-lifecycle tests in casehubio/connectors were the first casualty.

The fix follows the same `@DefaultBean` displacement pattern used across platform's sixty-odd NoOp beans. A `NoOpPluginRegistry` returns empty for all reads and silently accepts registrations — safe enough that Quarkus starts, useful enough that nothing throws. When a real registry arrives on the classpath, Quarkus displaces the NoOp automatically.

![Before/after: @DefaultBean displacement for PluginRegistry and ServiceRegistry](images/defaultbean-displacement-before-after.svg)

`CdiServiceRegistry` had the opposite problem: it was `@ApplicationScoped` but not `@DefaultBean`, meaning it couldn't be displaced. A downstream app providing its own `ServiceRegistry` would hit an ambiguous dependency. Adding `@DefaultBean` makes it behave like every other safe-default in the platform — present when nothing else is, invisible when something better arrives.

The interesting failure mode here is how the gap survived: `StepPluginExecutor` had thorough unit tests, and `CompositePluginRegistry` — a real working implementation — existed in the same module. But neither was a CDI bean. The Jandex index listed the classes; CDI just had nothing to inject. The lesson is one that keeps repeating in this codebase: if a class gets `@Inject`, something needs `@DefaultBean`.
