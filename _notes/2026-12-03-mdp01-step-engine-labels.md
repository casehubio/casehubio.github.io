---
layout: post
title: "Teaching the Step Engine to Read Its Own Labels"
date: 2026-12-03
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [yaml-step-runtime, annotations, type-coercion, testing]
---

# Teaching the Step Engine to Read Its Own Labels

The YAML step engine has had annotation support since the Walker gained `callHandlers` — a recursive traversal that visits every step in a resolved tree and calls `DomainAnnotationHandler` implementations for any step carrying `#@` annotations. The gap: handlers received `AnnotationContext.UNKNOWN` as their document context. A handler that needed to behave differently for a playbook versus a goal had no way to tell which one it was processing.

The fix threads annotation extraction and context through `PlaybookRunnerCore`. The raw YAML is scanned for `#@` annotations via `AnnotationExtractor.extract()` before Jackson parsing — annotations live in YAML comments, so they vanish once the parser runs. The extracted `AnnotationMap` feeds into `Walker.resolve()` so annotations attach to their resolved steps, then `Walker.callHandlers()` receives `AnnotationContext("playbook", Map.of("name", playbookName))` instead of `UNKNOWN`.

![AnnotationContext flow through PlaybookRunnerCore](images/2026-12-03-annotation-context-flow.svg)

The design decision that made this clean: `AnnotationContext` stays on the handler call path, not threaded through the resolution API. Walker's `resolve()` overloads already have six signatures — adding a parameter to all of them for something only handlers consume would have polluted the API for no benefit. The 2-arg `callHandlers(steps, handlers)` still delegates to `UNKNOWN` for backward compatibility; callers that care pass the 3-arg version.

The `authn-social-jpa` module had a `JpaStaticCredentialStore` with no test coverage. The abstract contract test base (`AbstractStaticCredentialStoreTest`, 20 tests covering store/find/rotate/revoke/lookup) existed in the testing module, and both the in-memory and Spring JPA implementations extended it. The Quarkus JPA version was the missing leg. The fix uses H2 with a programmatic `EntityManagerFactory` and RESOURCE_LOCAL transactions — no Quarkus augmentation needed. Reflection sets the `@Inject` EntityManager and `@ConfigProperty` grace-period TTL on the store, and transaction rollback in `@AfterEach` keeps tests isolated.

The last fix was type coercion. `PluginScanner.mapType()` returned `ParameterType.OBJECT` for `LocalDate`, which triggered strict `instanceof` checking against the YAML value — always a String. The fix maps `LocalDate` to `ParameterType.STRING` (the same treatment enums get), adds String-to-LocalDate parsing in `extractParam()`, and handles the reverse direction in `coerceParams()` for cases where a `LocalDate` object arrives directly. The round-trip through `toString()` and `parse()` is a small price for keeping validation consistent.

![PluginScanner type coercion for LocalDate](images/2026-12-03-localdate-coercion.svg)

Other `java.time` types (`LocalDateTime`, `Instant`, `Duration`) have the same problem — the pattern is identical, just more cases in the same two methods.
