---
layout: post
title: "Hardening the Invisible Layers"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [credential-lifecycle, ownership-enforcement, goal-preflight, step-plugins, security]
---

# Hardening the Invisible Layers

Three changes to platform today that share a common trait: none of them add visible features. They all harden infrastructure that's invisible when it works and catastrophic when it doesn't.

## Credentials That Never Leave

The credential lifecycle — ACTIVE → GRACE_PERIOD → REVOKED — was already correct at query time. `lookup()` skips expired records. But the rows never left the table. On a system running long enough, the `authn_static_credential` table grows without bound.

![Credential lifecycle with retention purge](images/credential-lifecycle.svg)

`CredentialRetentionPurge` follows the same pattern as the existing `AclRetentionPurge`: two `@Scheduled` methods, configurable cron and retention periods, bulk JPQL deletes. REVOKED credentials are purged after 365 days, GRACE_PERIOD credentials 30 days past their `expiresAt`. The Spring counterpart already existed — this fills the Quarkus gap.

The retention periods are deliberately generous. A year for revoked credentials means audit trails survive well past any reasonable investigation window. Thirty days for grace-period credentials means even a rotated credential that someone forgot to update in a downstream system has time to be noticed.

## Ownership at the Right Layer

`WebAuthnCredentialStore.delete(credentialId)` took a credential ID and deleted it. No questions asked. The endpoint layer wrapped it in a find-filter-delete sequence to enforce ownership, but that's the wrong place for a security boundary — any other caller of the SPI could skip the check entirely.

The fix adds `delete(credentialId, actorId, tenancyId)` with a default method that delegates to the original for backward compatibility. The JPA implementation does the right thing: a single atomic `DELETE WHERE credentialId = :id AND actorId = :actorId AND tenancyId = :tenancyId`. If nothing matches, it throws `SecurityException`. No TOCTOU race, no two-step lookup-then-delete.

Claude caught an interesting subtlety during review: the in-memory implementation I'd written used `get()` then `remove()` — two separate operations on a `ConcurrentHashMap`. Individually thread-safe, but not atomic together. Another thread could remove the credential between the ownership check and the actual removal. The fix uses `compute()` to make the check-and-remove a single atomic operation.

## Declarative Goals Need Generic Primitives

The goal pre-flight model in desiredstate can declare what a goal needs (`satisfied-when`) and how to achieve it (`achieve`). But the step types referenced in those declarations have to exist somewhere. The Signal connector's goal chain needed seven step types — five generic enough for platform, two domain-specific enough for connectors.

![Step type architecture for goal pre-flight](images/step-type-architecture.svg)

The three condition probes — `field-present`, `capability-check`, `json-rpc` — follow the existing probe pattern: `@Plugin` records with `capability = "condition-probes"`, returning `Map.of("satisfied", true, ...)` on success. The `ConditionProbeEvaluator` in desiredstate resolves them from `PluginRegistry` by step type name and executes them. All three are pure checks with no side effects.

The two achieve steps are different. `prompt-field` and `request-intervention` need a runtime to do the actual work — a CLI to show a prompt, a web UI to present an intervention request, an agent to handle escalation. The plugins define the contract; the runtime provides the implementation via `ServiceRegistry`. When no implementation is registered, the generated binder fails fast — the step can't execute without a runtime to delegate to.

`field-present` is the interesting outlier. It needs to check whether a *dynamically named* field exists in the execution context — the field name itself comes from a parameter. That's something `@Plugin` records can't do, since the annotation processor extracts components by their declared names. So it implements `Action` directly with a `Definition.of()` builder, the same pattern as `EmitEventPlugin`.

The design question that matters here isn't any individual step type — it's the boundary between platform and domain. `json-rpc` is a generic network probe. `wait-for-sms` is Signal infrastructure. The line sits at "would a goal in a different domain ever need this?" If yes, platform. If no, the connector owns it.
