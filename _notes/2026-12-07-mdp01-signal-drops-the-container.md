---
layout: post
title: "Signal Drops the Container"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [signal, unix-socket, json-rpc, transport, zero-config]
---

# Signal Drops the Container

The Signal connector used to need a Docker container running signal-cli-rest-api — an HTTP server wrapping signal-cli's native daemon. Three connections (HTTP for send, WebSocket for receive, another HTTP for the outbound connector in `core`), two protocols, a container to manage, and an `api-url` field the user had to configure. For a messaging app that prides itself on simplicity, this was a lot of moving parts.

signal-cli has always supported a native daemon mode that speaks JSON-RPC over a Unix socket. No container, no HTTP layer, no port allocation. We rewired everything to talk directly to that socket.

![Before and after transport architecture](images/signal-transport-before-after.svg)

## One connection, one protocol

`SignalTcpTransport` opens a persistent Unix domain socket to the signal-cli daemon and speaks newline-delimited JSON-RPC. Request/response correlation uses atomic IDs and a `ConcurrentHashMap` of pending futures. Notifications (inbound messages) arrive on the same connection — the reader thread dispatches them to registered listeners based on whether the JSON-RPC frame has an `id` field or not.

The interesting constraint: the reader runs on a virtual thread that must outlive any individual request but die cleanly when the connection drops. The `finally` block needs to both close the channel (so `isConnected()` returns false and the next `sendRequest()` triggers reconnection) and complete all pending futures exceptionally (so callers aren't left hanging). Getting the ordering wrong means the transport enters a permanently broken state where it thinks it's connected but can't write.

`SignalClient` now takes `(SignalTcpTransport, String configDir)` instead of an HTTP URL. The `jsonRpc()` method is three lines — delegate to the transport and unwrap the future. `downloadAttachment()` reads from the filesystem (`<configDir>/data/attachments/<id>`) instead of making an HTTP GET. The message listener API replaces `SignalWebSocket` entirely: `SignalInboundConnector.start()` registers a listener, `stop()` removes it.

## Phone number is the only config

The manifest shrinks to one user-visible field: the Signal phone number. The socket path (`~/.casehub/signal/signal-cli.sock`) and config directory (`~/.casehub/signal/`) are auto-resolved with sensible defaults. A user who has signal-cli installed and registered types their phone number and they're done.

The old `api-url` field — which every user had to know about even though the default was always `http://localhost:7583` — is gone. The old `SignalConnector` in `core` (which duplicated send logic via raw HTTP to avoid a module dependency) moved to `chat-signal` where it delegates to `SignalClient` like everything else.

## Health checks speak the same language

`HealthDeclaration` gained `type`, `socket`, and `method` fields alongside the existing `endpoint` and `interval`. When `type` is `json-rpc`, `ConnectorLifecycleOperations` dispatches to `ConnectivityChecker.checkJsonRpc()` — a one-shot socket open, JSON-RPC version call, and close. The setup wizard's health check now probes the daemon in the same language the connector uses to talk to it.

The two-arg constructor `HealthDeclaration(endpoint, interval)` still works, so every existing connector manifest is unaffected. Jackson YAML deserialisation handles the new nullable fields transparently.

## What it opens up

The goal system can now manage signal-cli as a local process — `signal-cli daemon --socket <path>` — without needing Docker. The goal YAMLs already reference the socket path for health checks and registration steps. Once desiredstate's `json-rpc` step type supports a `socket:` parameter (companion issue filed), the entire install-register-verify chain runs against the native daemon.

The transport is also the foundation for TCP fallback. `SignalTcpTransport` takes a socket path today, but the same JSON-RPC framing works over `localhost:7583` for containerised deployments. That's a config switch, not a code change.
