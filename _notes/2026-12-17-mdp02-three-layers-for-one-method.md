---
layout: post
title: "Three Layers for One Method"
date: 2026-12-17
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [vault, secrets, spi, architecture, quarkus, spring]
---

# Three Layers for One Method

The `SecretManager` SPI has a single method: `Map<String, Object> secret(String name)`. Adding HashiCorp Vault support means implementing that method against a different backend. The whole thing is about forty lines of meaningful code. So why three Maven modules?

CaseHub already has a three-layer pattern for expression evaluation: `expression-core` holds framework-neutral logic, `expression` wires it into Quarkus CDI, `expression-spring` does the same for Spring Boot. The pattern exists because the platform ships on both stacks. When I added Vault support, the question wasn't whether the pattern fit — it was whether the abstraction in the core layer was too thin to justify.

The core module defines `VaultKvReader`: an interface with one method, `Map<String, String> readSecret(String path)`. The implementation, `VaultSecretManagerCore`, takes a reader and a mount point, builds the Vault path, calls the reader, and runs the result through `PropertyMapBuilder` to turn dotted keys like `model.name` into nested maps. That's it. The entire class is under twenty lines of logic.

The Quarkus module wraps Quarkiverse's `VaultKVSecretEngine` as a `VaultKvReader` and exposes `VaultSecretManager` as `@ApplicationScoped`. Because the existing `MockSecretManager` is `@DefaultBean`, there's no priority annotation, no alternative declaration — just being `@ApplicationScoped` on the classpath is enough to displace it. The CDI wiring amounts to a constructor and a delegation call.

The Spring module has an asymmetry worth noting. Spring Cloud Vault's `VaultKeyValueOperations` is already bound to a mount point when the bean is created, so the reader has to strip the mount prefix from the path that `VaultSecretManagerCore` constructs. It's a small impedance mismatch — the core builds `mount/secretName` uniformly, and the Spring side peels it back to just `secretName` before calling. Not elegant, but the alternative (pushing mount-point awareness into the core's API surface) would leak framework concerns upward.

The case for a shared core with one real method in it comes down to what happens without it. Two standalone modules would each have their own path construction, their own `PropertyMapBuilder` call, their own null-check-and-throw. It's ten lines of duplication — not enough to cause bugs today, but enough to diverge silently when someone adds caching or rotation later. Issue #882 is exactly that: caching and rotation layered on top of `SecretManager`. When that lands, there's one place to intercept, not two.

The Quarkiverse Vault extension brought a pleasant surprise during testing. Instead of wiring up Testcontainers manually, the extension's Dev Services started a Vault container automatically — the test just needed `@InjectMock` on `VaultKVSecretEngine` and the CDI context handled everything. Quarkus Dev Services continues to be one of those features that earns its keep quietly.

Three modules, seventeen tests, one SPI method. The interesting part isn't the Vault integration — that's plumbing. It's the decision to maintain a three-layer boundary for something that barely needs two layers. The pattern pays off not because the abstraction is thick enough to need it, but because every other CaseHub module that follows this convention can find the boundary in the same place.
