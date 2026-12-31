---
layout: post
title: "Resources Grow Up"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [architecture, resource-management, spi, factory-pattern, goal-validation]
---

# Resources Grow Up

The [previous entry](2026-12-31-mdp02-providers-are-connectors.md) shipped the resource infrastructure — `ResourceRegistry`, `ResourceOperations`, the three-part key `(connectorId, instanceName, resourceType)`. What it didn't ship was the second dimension of that key. Named instances were structurally supported but never registered. `MobilePlatformResourceRegistrar` only knew about the default.

This session closed the gaps: test coverage for the resource paths that existed but weren't exercised, removal of a deprecated shim that was no longer needed, and — the interesting part — generalizing resource registration from a mobile-specific startup observer to a connector-level factory pattern that handles multi-instance providers and event-driven updates.

## The generalization that shouldn't have waited

`MobilePlatformResourceRegistrar` was `@ApplicationScoped`, injected `List<MobilePlatform>`, and registered resources for each platform at startup. It worked for the default instance. But named instances — Twilio sub-accounts, additional Numbrrs API keys — are created at runtime when users configure credentials. The startup observer never sees them.

The obvious fix: observe `CredentialStored` events and register the new instance's resources. But doing that inside `MobilePlatformResourceRegistrar` means every future platform SPI (bank accounts, mailboxes, calendars) would need its own registrar with the same event-observation boilerplate.

The pattern that fell out instead:

```java
public interface ResourceOperationsFactory {
    String connectorId();
    List<ResourceOperations> create(
        Function<String, Optional<String>> credentialResolver);
}
```

Each platform module provides a factory bean. Numbrrs knows it needs `api-key`. Twilio knows it needs `account-sid`, `auth-token`, and `from`. The factory takes a credential resolver — a partially-applied function over `ProviderCredentialFacade` scoped to a specific instance — and returns the resource operations for that instance.

![Before: mobile-specific, default-only registration. After: generalized factory pattern with event-driven instance registration.](images/resource-factory-pattern.svg)

`ConnectorResourceRegistrar` orchestrates: at startup it enumerates existing instances from `credentialFacade.instanceNames()`, at runtime it responds to `CredentialStored` events. The mobile-specific registrar was deleted — 54 lines replaced by a pattern that any platform SPI can adopt by implementing one interface.

## The credentialKey trap

Claude caught this in the review. `CredentialStored.credentialKey()` is the auth family name — `"google"`, `"twilio"`. But `ResourceOperationsFactory` is keyed by connector ID — `"calendar-google"`, `"twilio"`. For mobile platforms the two happen to match (Twilio's connector ID is `"twilio"`, its family name is `"twilio"`). For Google Calendar, they wouldn't. The trigger was silently passing `"google"` to a factory map that only knew `"calendar-google"`.

The fix mirrors what `SetupAutoTrigger` already does: resolve the credential key to all matching connector IDs via `ConnectorRegistry.connectorsByCredentialKey()`, then call `registerInstance` for each. A one-line change that would have been a silent failure for the first family-based resource provider.

## Goal-level resource requirements

The other structural gap: goal YAML files could express `#@requires(capability: sms, sub: receive)` but not `#@requires(resource: phone-number)`. The `GoalRequirement` sealed interface in `desiredstate` only had `Named` and `Capability` subtypes.

![GoalRequirement sealed hierarchy — Named, Capability, and the new Resource subtype.](images/goal-requirement-sealed.svg)

Adding `Resource` was straightforward — a new record, factory methods, parser updates for `resource:` in `#@requires` annotations. The ripple was predictable: Java's exhaustive switch enforcement flagged every `GoalEdge`, `GoalRegistry`, and `GoalResolver` switch expression that needed a new case. Resource requirements are build-time warnings (not runtime dependencies in the goal graph), so the resolver cases are no-ops — the resource registry handles satisfaction at runtime, not the goal planner.

![Resource validation operates at two layers — build-time graph validation warns about missing providers, runtime dependency resolution checks if they're configured.](images/resource-validation-layers.svg)

## What this opens up

The factory pattern is the interesting piece looking forward. When bank platforms gain account resources, or email platforms gain mailbox resources, the entire registration and instance lifecycle is already built. Write a factory, declare the credentials, and `ConnectorResourceRegistrar` handles startup enumeration, event-driven updates, and cleanup. The three-part registry key is finally earning its keep.
