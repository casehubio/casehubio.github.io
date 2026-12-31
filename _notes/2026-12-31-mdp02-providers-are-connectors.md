---
layout: post
title: "Providers Are Connectors"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [architecture, resource-management, spi, provider, dag]
---

# Providers Are Connectors

The issue started as "decouple resource selection from provider configuration." Numbrrs has a `numbers` field in its auth config where the user manually lists phone numbers — but the Numbrrs API can list available numbers. The field is configuration pretending to be a resource.

I expected the fix to be straightforward: add a resource operations interface, teach Numbrrs to call its API, done. But the brainstorming conversation surfaced something deeper. The question "is Numbrrs a provider or a connector?" led to a reframing that changed the entire design.

## The split that shouldn't exist

The connectors repo had two manifest schemas: `ProviderManifest` for auth grouping (Google, Microsoft, Twilio) and `ConnectorManifest` for individual integrations. The idea was that a provider is a credential family — Google is a provider because calendar-google, document-google, and email-google all share one OAuth consent.

But Numbrrs doesn't fit that model. It has one connector. It authenticates with an API key. It provides phone numbers that other connectors need. In the old model, it's not a provider — it has no `ProviderManifest`. It's just a connector that happens to declare `provides: [sms[receive], number-info]`.

The real question: what is a provider? Not a credential family. A provider is an external service. It provides things — credentials, resources, capabilities. Some providers have one connector (Numbrrs), some have many (Google). The family relationship is just multiple connectors depending on the same provider's credentials. And a provider connects you to an external service, which makes it… a connector. One whose role is auth and resources rather than a specific capability like "send SMS."

## The DAG

Once you see providers and connectors as the same thing — entities with `provides` and `requires` — the dependency graph becomes a DAG with three tiers:

![The connector dependency DAG — providers at the top, resources in the middle, integrations at the bottom](images/resource-dag.svg)

Root providers sit at the top with no upstream connector dependencies — they need only user-supplied credentials. Leaf integrations sit at the bottom — the capabilities consumers actually use. Resources are what flows between them. The setup wizard is walking this graph upward from an unsatisfied leaf to a satisfied provider. The existing backward chaining model already does this for capabilities; the insight is that resources and credentials follow the exact same pattern.

The practical consequence: `provides`/`requires` becomes the universal wiring mechanism for auth, resources, and capabilities. One resolver, one graph, one model.

## What we built

The full manifest unification is a follow-up — that's a cross-repo refactor touching every loader, registry, and lifecycle processor. This session implemented the resource layer: the first step toward the unified model.

![Resource SPI layering — generic operations in connectors-api, typed interfaces in mobile-spi, implementations per provider](images/resource-spi-layers.svg)

The design has three layers. At the top, `ResourceOperations` and `ResourceProvisioning` in connectors-api — generic interfaces that any platform SPI can implement. In the middle, `NumberInfo` and `NumberProvisioning` on `MobilePlatform` — typed interfaces that keep the domain-specific API (phone numbers with capabilities, country codes, number types) while bridging to the generic layer via `asResourceOperations()`. At the bottom, the provider implementations.

Numbrrs now calls `GET /api/v1/numbers` instead of wrapping a static config string. Its `numbers` auth field is gone. Twilio gained full lifecycle support — search available numbers, purchase with TOCTOU retry (a number found by the search API can be purchased by someone else between search and purchase, so the provisioner walks the candidate list), and release.

The manifest schema gained a `resources` declaration alongside the existing `provides`:

```yaml
connector:
  id: numbrrs
  resources:
    - resource: phone-number
      operations: [list]
  provides:
    - capability: sms
      sub: [receive]
```

And `requires` can now reference resources:

```yaml
requires:
  - resource: phone-number
    reason: "Need a phone number for Signal registration"
```

The `DependencyResolver` matches resource requirements the same way it matches capabilities. The `GoalGraphValidator` checks at build time that every required resource has a provider on the classpath.

## The generic step

The old `SelectNumberPlugin` was mobile-specific — it iterated `MobilePlatformService`, checked `NumberInfo`, picked the first match. The new `SelectResourcePlugin` works through the `ResourceRegistry`, which maps `(connectorId, instanceName, resourceType)` to `ResourceOperations`. Any platform SPI that provides resources can register — mobile today, bank accounts and mailboxes tomorrow. Signal's goal file changed one line:

```yaml
# was: select-number with capability: number-info
- select-resource:
    resource: phone-number
    filter: {capabilities: SMS}
```

The old plugin stays as a deprecated shim delegating to the new one.

## What it opens up

The resource SPI is a building block, not the destination. The unified DAG model — where `ProviderManifest` merges into `ConnectorManifest` and credentials become another thing in the `provides` vocabulary — is next. The admin UI should eventually show two views on the same graph: "what services have I connected?" and "what can I use?" That's not built yet, but the resource layer proves the pattern works across provider types.

The Twilio validation confirms the abstraction holds for complexity: sub-accounts map to named credential instances (each with their own number pool), number types (local, toll-free, mobile) map to search criteria attributes rather than separate resource types, and the full lifecycle (list + provision + release) works through the same `ResourceProvisioning` interface that Numbrrs uses for list-only.
