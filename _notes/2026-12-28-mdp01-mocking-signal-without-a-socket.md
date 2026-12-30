---
layout: post
title: "Mocking Signal Without a Socket"
date: 2026-12-28
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [signal, testing, mock, goal-chain, fixture]
---

# Mocking Signal Without a Socket

Signal is the most demanding connector in the fixture showcase. Every other connector needs either an API key or an OAuth consent flow. Signal needs a running daemon, a registered phone number, and an SMS provider to deliver the verification code. That's three layers of infrastructure before you can send a single message.

The question was whether the fixture could demonstrate Signal's full goal chain — the six-goal dependency graph from "is signal-cli installed?" through "is the number registered?" — without requiring any of that infrastructure to exist.

## The transport trick

`SignalTcpTransport` is a concrete class. Its constructor stores a socket path; `connect()` opens the Unix socket; `sendRequest()` writes JSON-RPC over the wire. Everything goes through two methods: `sendRequest` for outbound calls and notification listeners for inbound messages.

`MockSignalTransport` extends it. Constructor passes `"mock"` as the socket path and never calls `connect()`. `sendRequest` dispatches to an in-memory stub map instead of writing to a socket. The real `SignalClient` sits on top unchanged — it calls `sendRequest` and parses the JSON response exactly as it would with a real daemon. The goal chain's `json-rpc` probes (`version`, `listAccounts`, `register`, `verify`) all go through the same path.

The interesting part is state progression. The `signal-registered` goal checks whether the phone number appears in `listAccounts`. The mock starts with an empty list. After `register` + `verify` succeed, it adds the number. The goal's `satisfied-when` probe sees the transition and marks the goal satisfied — the same state machine the real daemon uses, just without the daemon.

![Mock mode stack — real code vs faked layers](images/signal-fixture-mock-stack.svg)

## Loopback

The spec called for a messaging smoke test: send a message, verify it arrives back through the inbound path. In production, Signal delivers notifications over the same socket connection — `SignalTcpTransport`'s reader thread picks them up and fires them through registered listeners.

The mock replaces this with synchronous loopback. When `sendRequest("send", ...)` is called, the mock builds a notification envelope matching the format `SignalMessageParser` expects and fires it through the listener chain. `SignalClient` parses it, dispatches to `SignalInboundConnector`, which creates an `InboundMessage` and fires a CDI event. The whole outbound-to-inbound path exercises real code — only the wire is fake.

## The SMS provider problem

Signal's registration flow depends on an SMS provider. The `sms-receive` goal checks whether any `MobilePlatform` offers the `sms/receive` capability. The `wait-for-sms` step polls `Sms.listMessages()` looking for a message matching `Signal.*?(\d{3}-\d{3})`. In production, that's Numbrrs or Twilio delivering a real verification code.

`MockSmsPlatform` implements `MobilePlatform` with two capabilities: `NumberInfo` returns a test phone number; `Sms.listMessages()` returns a canned message with the verification code `123-456`. The `WaitForSmsPlugin` finds the match on its first poll, extracts the code, and the registration step uses it to call `verify`. Self-contained, no network calls, no waiting.

## CDI wiring

`SignalFixtureBeans` produces the transport bean with `@Alternative @Priority(1)`, overriding whatever the connector lifecycle processor creates from the manifest. A single config property — `casehub.signal.mock=true` — switches between mock and real transport. The `GoalStateEvaluator` in `FixtureBeans` gets one addition: when mock mode is active, `signal-cli-installed` returns `true` without checking the OS path. Every other goal resolves through its normal probe against the mock infrastructure.

The fixture's existing UI picks up Signal automatically — `ConnectorRegistry` discovers the manifest, `FixtureResource` exposes it. No frontend changes needed.

## What the review caught

Claude's code review flagged a listener leak in the loopback tests. The test was adding a lambda listener but trying to remove a method reference — a different object. `CopyOnWriteArrayList.remove()` uses reference identity for lambdas, so the removal was a silent no-op. Since the transport is `@ApplicationScoped` and shared across test classes, dead listeners would have accumulated. The fix was assigning the listener to a variable before adding.

It also caught a phantom CDI bean: `mockSmsPlatform()` was producing a no-op `MobilePlatform` in real mode, registering a useless `no-mock-sms` platform in the service. Switching to `@IfBuildProperty` makes the bean conditional — it doesn't exist at all when mock mode is off.

## The synthetic bean gap

The transport-level tests proved the mock works. The next step was sending through `ChatPlatform.messaging()` — the full CDI stack from `ChatPlatformService` down through `SignalChatPlatform`, `SignalClient`, to `MockSignalTransport`.

It didn't work. `ChatPlatformService` collects all `ChatPlatform` beans via `@All List<ChatPlatform>`. Teams, Discord, and REF showed up. Signal didn't. The connector lifecycle processor creates `SignalChatPlatform` as a synthetic bean typed only as the concrete class — `SyntheticBeanBuildItem.configure(DotName.createSimple("...SignalChatPlatform"))`. Quarkus synthetic beans don't automatically inherit their implemented interfaces as bean types the way regular CDI beans do. So `@All List<ChatPlatform>` never sees it.

The other chat platforms dodge this because they're produced by conventional CDI producer methods (`TeamsBeans`, `ChatRefBeans`, `ChatDiscordBeans`). Signal is the first connector where the lifecycle processor's manifest-driven bean creation is the only path — and the first to hit this typing gap.

The fix in the fixture is a one-line bridge producer in `SignalFixtureBeans`: inject `SignalChatPlatform` by concrete type, produce it as `ChatPlatform`. Same for `SignalInboundConnector` → `InboundConnector`. The proper fix — having the lifecycle processor add all implemented interfaces to its synthetic beans from the Jandex index — is tracked separately (#470).

With the bridge in place, the full stack works: send through `ChatPlatform.messaging()`, loopback fires through the mock transport, notification arrives at `SignalInboundConnector`. Seven tests cover registration, messaging, loopback fidelity, and discovery — all through the CDI-managed platform, not the raw transport.
