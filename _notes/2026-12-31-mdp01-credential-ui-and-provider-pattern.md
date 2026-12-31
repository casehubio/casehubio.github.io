---
layout: post
title: "Credentials That Remember Being Deleted"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [credentials, ui, backward-chaining, goal-model, provider-strategy]
---

# Credentials That Remember Being Deleted

The credential management UI had accumulated enough regressions that the whole
thing needed a session-length pass. What started as "delete doesn't work" turned
into a redesign of how provider-sourced credentials are stored, displayed, and
resolved — and surfaced a pattern question that matters beyond this connector.

## The Sentinel Problem

Deleting a credential that comes from `application.properties` or an environment
variable is a surprisingly subtle problem. The old code cleared the in-memory
store, but the config fallback was still there — restart the application and
the credential reappeared. The user thinks they deleted it; the system disagrees.

The fix is a `__DELETED__` sentinel stored in the delegate credential facade.
When `ConfigAwareCredentialFacade.remove()` detects that a config or env source
exists for the field, it doesn't actually remove — it stores the sentinel value
instead. On `resolve()`, the sentinel short-circuits before the config fallback
runs. The credential stays dead across restarts.

![Credential sentinel lifecycle](images/credential-sentinel-lifecycle.svg)

The nice property: `store()` overwrites the sentinel with a real value, so
re-adding a credential after deletion works naturally. No special "un-delete"
path needed.

## via: References and the Display Problem

When Signal needs a phone number and Numbrrs provides it, the backward chaining
stores `via:numbrrs` as the credential value for Signal's `number` field. This
is the right storage model — it tracks provenance. But showing `via:numbrrs` to
a user editing their Signal credentials is useless. They want to see the actual
phone number.

The resolution lives in `resolveProviderValue(providerId, fieldName)` — a
generic method that takes the provider ID and the field being resolved, looks up
the provider's credentials for a matching field name, and falls back to the
first non-sensitive field with a value. No reference to mobile platforms,
phone numbers, or any specific connector. The UI shows the resolved number
with a "via numbrrs" source badge as secondary information.

![via: reference resolution flow](images/via-reference-resolution.svg)

The same session that wrote this method initially hardcoded it to use
`mobilePlatformService.numberInfo().listNumbers()` and a hardcoded `"numbers"`
field name. I caught this and pushed back — if the pattern can't survive
a second connector, it's not a pattern. The generic version resolves through
the credential facade using the provider's manifest field declarations.

## The Inline Wizard

The old flow opened a new browser window for credential forms — a modal
interruption that destroyed the user's context. The fix is an inline panel:
clicking a connector row in the credential list opens the setup wizard beside
it in a side-by-side layout. The credential sidebar collapses to 220px, the
wizard gets `flex: 3`. A back arrow (aligned pixel-perfect with the + Add
button) dismisses the wizard.

![Inline wizard layout](images/inline-wizard-layout.svg)

This required the credential list to be interactive while the wizard is open —
clicking a different connector row switches the wizard to that connector. The
wizard is data-driven through the `graph` property: the host fetches the setup
graph, sets it on the component, and handles events. No self-fetching components.

## Edit-in-Place

Clicking "Change" on configured credentials used to clear all stored values and
restart the credential form from scratch — destructive by default. The fix is
an edit form pre-populated with current values from `editableFields`, which are
built server-side with resolved values (including via: references) and source
metadata. The user sees what they have and can modify individual fields.

The credential form filter deserves a note: it shows fields that are `required
OR !sensitive`. This means required sensitive fields (like API keys) appear
because they must, optional non-sensitive fields (like custom URLs) appear
because they're safe to show, and optional sensitive fields (like webhook
signing secrets) are excluded because they're both unnecessary for basic setup
and risky to display.

## Nested Config Expressions

A bug in the connectivity checker: config expressions like
`${casehub.signal.socket-path:${user.home}/.casehub/signal/signal-cli.sock}`
weren't resolving because the regex matched the outer expression first, before
the inner `${user.home}` was resolved. The fix changed the regex to match
innermost expressions and loop iteratively, resolving inside-out. System
properties like `user.home` are checked via `System.getProperty` as a fallback.

## The Pattern That Matters

The session's most important output isn't code — it's the design question that
emerged from it. Currently, Numbrrs has a `numbers` field where you manually
list phone numbers. But the Numbrrs API can list available numbers and
potentially provision new ones. That `numbers` field is configuration that
belongs at the consumer level, not the provider level.

![Provider resource strategy](images/provider-resource-strategy.svg)

The pattern: provider connectors authenticate and manage their resources
through their own admin surface. Consumer connectors select from (or provision
through) the provider's resource pool during setup. Two entry points, one pool.
The provider isn't a dumb auth wrapper — it's a fully manageable resource with
its own surface for listing, provisioning, and releasing resources.

This is filed as a design issue. Numbrrs is the simple validation case. Twilio
is the acid test — sub-accounts, multiple number types, messaging services,
resources that span boundaries. If the pattern holds for Twilio without
special-casing, it's genuinely generic.
