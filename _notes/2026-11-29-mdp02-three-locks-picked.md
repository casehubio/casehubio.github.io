---
layout: post
title: "Three Locks Picked"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [intervention, cdi, service-connection, extraction, infrastructure]
---

# Three Locks Picked

The intervention queue — the pause-and-resume mechanism for handing a CAPTCHA or login wall to a human — was locked inside `WebPlatform`. Built for web content capture, it sat in `web-spi` as a nested interface: `WebPlatform.InterventionManagement`. Any code that wanted the same pattern for connector setup flows (automated OAuth consent hitting a CAPTCHA, Signal phone verification pausing for SMS) had to depend on the entire web platform stack.

The queue itself is three classes. `InterventionRequest` (a record), `InterventionQueue` (a `ConcurrentHashMap` with timeout eviction), and the `InterventionManagement` interface that exposes submit/pending/resolve. The implementation is small enough that the coupling felt harmless — until it wasn't. Connector setup lives in `connectors-api` and `graphql`, not in `web`. Pulling in `web-spi` just for a queue pattern is the kind of dependency that compounds.

We extracted all three into `connectors-api` under `io.casehub.connectors.intervention`, with a new `InterventionService` interface that `InterventionQueue` now implements. `WebPlatform.InterventionManagement` stays exactly as it was — the existing implementations delegate to the same queue through the same calls. The existing `SessionTransfer` and `BrowserCookie` stayed in `web-spi` — those are genuinely browser-specific.

![Intervention extraction — before and after](images/intervention-extraction.svg)

The second issue was subtler. In standalone deployments, `FamilyConnectionProvider` handles OAuth tokens for Google, Microsoft, and other family-based connectors. It reads from `ProviderCredentialFacade` — the credential store that the consent flow writes to. In full-platform deployments, `ServiceConnectionProviderCore` handles social login tokens from `OAuthTokenStore`. Both implement `ServiceConnectionProvider`. CDI picks one — whichever isn't a `@DefaultBean` wins. The connector family tokens become invisible.

The fix is a composite. `CompositeServiceConnectionProvider` injects all `ServiceConnectionProvider` beans via `@Any Instance<>`, filters out itself and `FamilyConnectionProvider`, and whatever remains is the platform provider. For `getAccessToken`, it tries the platform first; on `ServiceConnectionException`, it falls back to the family provider. For `listConnections`, it merges both, preferring connected entries over disconnected duplicates. In standalone deployments where no platform provider exists, it degrades to pure family passthrough — identical behaviour to what `FamilyConnectionProvider` delivered alone.

![Composite provider dispatch](images/composite-provider.svg)

Claude caught a CDI ambiguity I'd missed. Both the composite and the platform's `ServiceConnectionProviderCore` are non-`@DefaultBean`. In the full reactor, that's an `AmbiguousResolutionException`. Adding `@Alternative @Priority(1)` to the composite resolved it — it always wins CDI resolution, discovers the platform bean at construction time, and delegates to it.

The third fix was the MCP server's test suite, which hadn't compiled since the lifecycle and Gmail push modules were added to the classpath. Three distinct failures: `SetupAutoTrigger` couldn't find `ConnectorRegistry` (the lifecycle extension's synthetic bean isn't registered in MCP test context), `CredentialFormService` couldn't find `StaticCredentialStore` (platform dependency absent), and `GmailWatchManager`'s config properties used `defaultValue = ""` which SmallRye treats as null. The ConnectorRegistry and StaticCredentialStore fixes were `@DefaultBean` producers in `McpServerBeans`. The Gmail fix was switching from `String` with `defaultValue = ""` to `Optional<String>` — the idiomatic Quarkus approach for truly optional config.

The connector infrastructure now works across all three deployment modes: standalone (family provider only), MCP server (reference providers, no platform), and full platform (social login + family consent coexisting). Each mode sees only the beans it needs, with `@DefaultBean` and `@Alternative` doing the selection.
