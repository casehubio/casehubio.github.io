---
layout: post
title: "One Signal Account Was Never Enough"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [credentials, named-instances, lifecycle-processor, jandex, multi-account]
---

# One Signal Account Was Never Enough

The credential store has always supported multiple records per provider — `StaticCredentialRecord` already had `name` and `isDefault` fields, and `StaticCredentialStore` already offered `findByName`, `findAllForProvider`, `deleteByName`, and `setDefault`. The data model was ready. The resolution layer wasn't.

`ProviderCredentialFacade` — the interface every connector uses to look up its credentials at runtime — had `resolve(providerId, field)`. Two arguments. One instance per provider, forever. If you wanted a second Signal phone number or a work Google account alongside a personal one, the facade had no way to express that.

## The Composite Key

The core insight: a name dimension doesn't need a new data structure. A composite key `"providerId/name"` in the existing `Map<String, Map<String, String>>` does it. `resolve("signal", "number", "+447700900001")` becomes `resolve("signal/+447700900001", "number")` internally. Existing entries without a `/` are the `"default"` instance. No migration, no file format change, full backward compatibility.

![Composite key storage pattern](images/composite-key-credential-storage.svg)

The three-arg overloads are default methods on the interface, delegating through a private static `compositeKey()` helper. Every existing two-arg caller compiles unchanged. The implementations — `PersistentCredentialFacade`, `InMemoryCredentialFacade`, `ConfigAwareCredentialFacade` — each override `instanceNames()` to scan their internal maps for the prefix pattern. `ConfigAwareCredentialFacade` has one interesting wrinkle: environment variables and config properties only apply to the default instance. Named instances resolve exclusively from the credential store. Phone numbers with `+` in them make terrible environment variable names, and the design intention is right anyway — env/config is for deployment-time defaults, not for runtime-managed multi-account credentials.

## Where the Name Comes From

The instance name is not a free-text label. It's the credential's own identity field. For Signal, that's the phone number. For Telegram, the bot token. For Google, the email address. The manifest declares which field provides the name:

```yaml
connector:
  id: signal
  auth:
    type: phone-verify
    name-field: number
    fields:
      - name: number
        description: "Signal phone number"
```

When `CredentialFormService` processes a credential submission and the manifest declares `name-field`, the submitted value for that field becomes the instance name. No separate "name this connection" prompt — the name is implicit in the data the user already entered.

## The Layer Stack

The change threads through six layers: the facade API, persistent storage, manifest declaration, registry tracking, provider config API, and credential form submission. Each layer needed its own awareness of the name dimension, and each passes it through differently.

![Named instance layer architecture](images/named-instance-layer-stack.svg)

The registry gained per-instance status tracking — `InstanceInfo(name, status, errorDetail)` as a `CopyOnWriteArrayList` per connector ID. I deliberately kept this separate from the existing per-type `RegisteredConnector` map rather than trying to unify them. The registry tracks one manifest per connector type (structural) and zero-to-many instances per connector (runtime state). Different lifetimes, different concerns.

The review caught a key mismatch here: `providerConfigureInstance` was registering instances under the provider family ID ("google"), but `updateInstanceStatus` was looking them up by connector ID ("calendar-google"). In multi-connector families those differ. The fix was straightforward — register per member connector, not per family — but it would have been a subtle runtime bug: instance status silently stuck at `UNCONFIGURED` for any family with more than one connector.

## The Jandex Fix

Alongside the named-instance work, I fixed a pre-existing bug in `ConnectorLifecycleProcessor` that had been filed as #470. Synthetic beans registered via `SyntheticBeanBuildItem.configure(DotName)` only declared the concrete class as a CDI type. If `SignalChatPlatform` implements `ChatPlatform`, the bean was invisible to `@All List<ChatPlatform>` injection points — the interface type was never registered.

![Jandex interface scanning fix](images/jandex-interface-scanning.svg)

The fix adds `CombinedIndexBuildItem` as a parameter to the `registerSyntheticBeans` build step. For each produced class, Jandex scans the class info and adds `.addType(ClassType.create(iface))` for every interface in the hierarchy, plus the superclass if it's not `Object`. Quarkus already has the Jandex index available at build time — it was always there, the build step just never used it.

## What This Doesn't Do

CDI beans still resolve the default instance's credentials. If you have two Signal phone numbers, one `SignalChatPlatform` bean exists — wired to the default. Multi-instance bean creation (a factory pattern, runtime producers) is a future concern that depends on use cases not yet defined: routing, load balancing, conversation-scoped account selection. The credential store knows about all your instances. The runtime connector doesn't — yet.

The pages-auth UI now renders named instances as sub-rows in the provider admin panel, with per-instance delete and a "+ Add another" button. But the UI is a thin shell over the API — the real work was in the resolution chain.
