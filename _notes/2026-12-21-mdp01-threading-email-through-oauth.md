---
layout: post
title: "Threading Email Through the OAuth Stack"
date: 2026-12-21
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [oauth, identity, service-connections, platform-api]
---

# Threading Email Through the OAuth Stack

Named connections landed last week — a user can now hold multiple OAuth credentials per provider. The UI needs a label for each row. Right now it falls back to the connection name, which is "default" for the first credential. Not informative.

The useful display is the OAuth identity email. When someone connects their Google account, the OAuth verify flow already extracts the email via `extractIdentity()` → `OAuthIdentity.email()`. It gets stored on the `IdentityBinding` for user resolution. But it was never carried through to `OAuthTokenRecord` or `ServiceConnection` — the two records the UI actually reads.

![Email data flow from OAuthIdentity through token storage to ServiceConnection](images/2026-12-21-email-data-flow.svg)

The fix is pure plumbing. Add `String email` as a nullable field to both records, thread it through three layers:

1. **`AbstractOAuthAuthenticationProvider.verify()`** — `identity.email()` is already in scope when the token record is constructed. One additional argument.

2. **`OAuthTokenEntity`** — a new nullable column, mapped in `fromRecord()`/`toRecord()`. No migration needed — Hibernate's `update` strategy handles it, and existing rows get `null`.

3. **`ServiceConnectionProviderCore`** — `listConnections()` and both `getConnection()` overloads pass `record.email()` through to the `ServiceConnection` they build. Disconnected connections get `null`.

The in-memory stores (`InMemoryOAuthTokenStore`, the test fixture in `OAuthTestFixtures`) reconstruct records in `updateTokens()`, `updateScopes()`, and `setDefault()`. Each of those needed `r.email()` added to preserve the field across reconstructions.

We removed the backward-compatible constructors entirely — no convenience overloads that default email to `null`. Every call site across 16 files now explicitly passes the email parameter. This touches 36 constructor calls, but each one is a conscious decision: "this caller does/doesn't have an email to pass." The alternative — hiding the field behind a convenience constructor — would let new callers silently forget to consider it.

The `ServiceConnection` record auto-exposes via GraphQL (it's a record component, and the schema generator picks it up). The downstream consumer in casehub-pages can read `connection.email` without any API changes on that side.

For the user, the difference is seeing "mark@gmail.com" and "mark@company.com" in their credential list instead of two rows both labeled "default."
