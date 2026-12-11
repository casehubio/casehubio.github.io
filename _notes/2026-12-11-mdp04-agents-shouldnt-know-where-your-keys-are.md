---
layout: post
title: "Agents Shouldn't Know Where Your Keys Are"
date: 2026-12-11
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [credentials, oauth, agents, mcp, sealed-types, architecture]
series: issue-1104-agent-credential-resolution
---

The two-tier credential architecture completes a split that was implicit in the codebase but never named. System credentials (org-wide API keys, vendor tokens) have been served by `ProviderCredentialFacade` since last week. User credentials (OAuth tokens, personal API keys) had no unified resolution path — an agent that needed a user's GitHub token had to know about both `ServiceConnectionProvider` and `StaticCredentialStore`, understand their different error models, and implement its own priority logic.

`AgentCredentialResolver` closes that gap. An agent asks for "github" and gets back a credential — or a typed explanation of why it can't have one. The resolution is opaque: OAuth tokens are checked first (with auto-refresh), static credentials are the fallback, and the agent never touches either store directly.

The interesting design tension was whether to cascade across scopes. If a user has no GitHub credential but the org does, should the agent fall through to the org key? I decided no — these are separate authorization intents. A user either wants their own credentials resolved, or they have permission to use system credentials. Mixing them in a single call would blur the audit trail and make it impossible to answer "whose credential was used?"

```java
var result = resolver.resolve("github", actorId, tenancyId);
switch (result) {
    case Resolved r -> useToken(r.credential().token());
    case NotFound n -> log.warn("No credential for " + n.provider());
    case ResolutionFailed f -> log.error(f.reason());
}
```

The sealed result type earned its complexity during the spec review. `Optional<ResolvedCredential>` was the first instinct, but it conflates "no credential exists" with "OAuth token expired and refresh failed" — fundamentally different failure modes that an MCP connector needs to distinguish to give a useful error to the LLM.

The OAuth failure path was the subtlest correctness issue. `ServiceConnectionException` is thrown for both "no connection" and "token refresh failed" — same exception class, same message shape. A naive catch-and-fallthrough silently returns a stale static key when the user intended OAuth. The fix: call `getConnection()` first. If the connection exists (CONNECTED or PARTIAL), any `getAccessToken()` failure is a refresh problem, not a missing connection. Only DISCONNECTED status falls through to static.

![Two-tier credential architecture](images/2026-12-11-credential-tiers.svg)

Audit is a CDI event — `CredentialResolved` carries metadata (who, which provider, what type, when) but never the token itself. Ledger integration for tamper-proof audit trails is downstream; platform fires the event and doesn't care who's listening. A structured log observer provides a minimum floor even without ledger on the classpath.

What this opens up: MCP connectors can now resolve credentials with a single tool call. The credential vault UI can show available credentials without querying two separate backends. And when ledger observes the audit event, users get a tamper-proof record of every credential access — without platform owning any audit persistence.
