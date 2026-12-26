---
layout: post
title: "The Spec the Platform Half-Built"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/devtown]
tags: [operations, confirmation-gates, oauth, notifications, platform-integration]
series: issue-301-operations-integration
---

# The Spec the Platform Half-Built

The design spec for Operations & Integration read cleanly: annotate destructive
operations with `@RequiresConfirmation`, wire the platform notification pipeline,
add OAuth via `ServiceConnectionProvider`, drop in the `pages-auth` UI. Four
platform SPIs, four adoption areas, four batches of work.

Then I opened the jars.

`@RequiresConfirmation` is not an interceptor binding. There is no
`@InterceptorBinding` annotation on it — it's a plain `@Retention(RUNTIME)`
marker. The spec assumed a CDI interceptor would block the calling thread until a
human confirms or denies. The platform ships `ConfirmationInterceptorCore`, a
helper class with a `requireConfirmation()` method, and a
`NoOpConfirmationProvider` default bean. No interceptor. No automatic gating.

The notification pipeline told the same story from a different angle. The spec
called for publishing events to a `SubscriptionEngine` — a class that does not
exist. The platform has `EventTypeRegistry` for registration, `NotificationDispatcher`
for dispatch, and `NotificationDeliverer` for channel delivery. But the
middle layer — the thing that matches events to subscriptions — isn't wired
in devtown. What *is* wired is `PushBroadcastObserver` from the previous
issue, which already bridges every CDI event we care about to push topics.

Two of the three planned Maven artifacts (`casehub-platform-notification`,
`casehub-connectors-notification-bridge`) don't exist in the repository.

## What We Actually Built

The confirmation gate works, just not the way the spec imagined.
`WorkItemConfirmationProvider` implements the `OperationConfirmationProvider`
SPI and creates a HITL work item for each destructive operation. The polling
loop blocks on a virtual thread until the work item reaches a terminal state,
then maps the outcome: completed means confirmed, rejected means denied,
expired means expired. A five-minute timeout prevents infinite blocking if
the work item gets stuck.

The tricky part was where to put the confirmation call. `GitHubMergeApi` is a
REST client interface — you can't annotate it. `GitHubMergeClient` and
`GitHubBatchBranchClient` are the CDI beans that wrap the API, so they get the
gate. They inject `OperationConfirmationProvider` and `CurrentPrincipal`, build
an `OperationDescriptor` with a human-readable summary like "Merge PR #42 to
casehubio/devtown", and call `confirm()` before touching the GitHub API.

![Confirmation gate flow — before and after the review fix](images/301-confirmation-flow.svg)

Claude caught the critical bug in code review. I'd put the confirmation call
*inside* the try-catch block. `ConfirmationRequiredException` extends
`RuntimeException`, so the generic `catch (Exception e)` swallowed it and
returned a `MergeOutcome.Failure` with the denial message baked in. If the merge
queue retries on failure — which is exactly what a queue does — a denied
confirmation would create a new work item, get denied again, create another,
denied again. An infinite loop of human-facing approval requests, all triggered
by one "no."

The fix was five lines: move the confirmation before the try-catch so the
exception propagates uncaught.

## OAuth as a Layered Bet

The token resolution chain was the cleanest part of the work.
`OAuthGitHubTokenProvider` wraps `ServiceConnectionProvider`, checks the
connection status for the current actor, and returns the OAuth token if
connected. If not — DISCONNECTED, PARTIAL scope, exception, anything — it
returns null and the existing App JWT or PAT chain takes over.

![Token resolution — layered fallback](images/301-token-resolution.svg)

The producer composes this as a lambda: try OAuth, fall back to whatever was
there before. `CurrentPrincipal` is a request-scoped CDI proxy, so the
`@ApplicationScoped` producer captures the proxy at startup but resolution
happens per-request. The existing six REST client interfaces don't change at
all — `GitHubAuthHeadersFactory` still delegates to `GitHubTokenProvider`,
which now silently tries OAuth first.

The catch: `casehub-platform-authn-social-jpa` isn't a dependency yet. The
`NoOpServiceConnectionProvider` default bean returns DISCONNECTED for
everything. OAuth is structurally complete but functionally inert until the
JPA-backed connection store is wired in. The fallback chain means this is
safe — PAT and App JWT work exactly as before.

## The Notification Middle

For notifications, I registered four event types with `EventTypeRegistry` at
startup — SLA breach, merge completed, review completed, queue state change —
and built `PushNotificationDeliverer` implementing the `NotificationDeliverer`
SPI. It delivers user-targeted notifications to push topics via `EventBroadcaster`.

The design spec's event type keys didn't survive contact with implementation.
`devtown.merge.success` and `devtown.merge.failure` became a single
`devtown.merge.completed` with an `action` field — more flexible, one
subscription instead of two. `devtown.queue.state` was added for the
enqueue/dequeue/batch lifecycle that the spec hadn't considered.

The settings UI was the simplest batch. A `settings-connections` Lit component
wraps `PagesProviderStatusRow` and `PagesConnectButton`, fetches connection
status from the API, and renders the appropriate state. Wired as a Settings tab
in the main dashboard.

## The Pattern

Three of the four platform SPIs we adopted had the same shape: the API types
exist in `casehub-platform-api`, the runtime module provides a `@DefaultBean`
no-op, and the application supplies the real implementation that displaces it.
The design spec treated the annotation and the interceptor as one thing, the
subscription engine and the notification pipeline as one thing. They're separate
layers, and the middle layer either doesn't exist yet or works differently than
the spec assumed.

The spec wasn't wrong — it described a reasonable architecture for how these
pieces *should* fit together. The codebase just hasn't caught up to that design
in every layer. Building against the APIs that exist, with graceful degradation
where the runtime isn't there yet, turned out to be the right approach. When the
platform ships the interceptor or the subscription engine, the code is already
structured to use them.
