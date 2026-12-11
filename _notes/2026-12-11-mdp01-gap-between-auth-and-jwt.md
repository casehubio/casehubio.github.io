---
layout: post
title: "The Gap Between Authentication and a JWT"
date: 2026-12-11
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [authn, session, identity, rest, security]
series: issue-1100-auth-ui-integration
---

# The Gap Between Authentication and a JWT

Browser auth flows have a structural problem. The OAuth callback returns an `AuthenticationResult` — principal, tenancy, groups, method — but the browser can't use that. It needs a JWT. And `AuthenticationResult` can't cross the browser boundary without creating a security hole, because a client that can POST arbitrary principal IDs can impersonate anyone.

I'd been looking at this from the wrong angle. The issue framed it as "expose `SessionManagerCore` over REST," which led to thinking about how to pass `AuthenticationResult` through the browser. That's the wrong question. The browser should never see it.

The fix is a composition endpoint. `SessionEndpointCore` takes the same three inputs the router already needs — method, challengeId, data — calls `AuthenticationRouter.verify()` internally, pipes the result into `SessionManagerCore.createSession()`, and hands back a `TokenPair`. One call, one round-trip. `AuthenticationResult` stays server-side.

![Session endpoint flow](images/session-endpoint-flow.svg)

The OAuth flow for a SPA becomes four steps: initiate with the social-auth endpoint, redirect to the provider, provider redirects back with code and state, POST to `/api/session/create` with method, challengeId, and data. The browser gets a JWT and a refresh token.

The same endpoint handles WebAuthn, password, and any future auth method — they all go through `AuthenticationRouter.verify()`. Refresh and revoke sit alongside create in the same `@McpDomain("session")` surface:

```java
@PlatformMutation("Authenticate and create a session")
public TokenPair create(String method, String challengeId,
                        Map<String, Object> data) {
    var result = authenticationRouter.verify(method, challengeId, data);
    return sessionManager.createSession(result);
}
```

Three lines. The security property is in what's absent — no `AuthenticationResult` in the request, no principal in the response body beyond what's encoded in the signed JWT.

The identity endpoint follows naturally. Once a browser has a JWT, it needs to know who it belongs to without decoding it. `GET /api/identity/me` returns a `UserProfile` assembled from `CurrentPrincipal` plus whatever enrichment SPIs are deployed — connected providers, passkey count, credential count. Each enrichment call is error-isolated: if the WebAuthn store isn't wired up, passkey count returns zero. The endpoint never fails because an optional module isn't there.

![Identity endpoint composition](images/identity-endpoint-composition.svg)

One discovery worth noting: the graphql-generator APT has a `domainFilter` in the authn module's pom.xml that explicitly lists which `@McpDomain` classes it processes. New domains don't get picked up automatically — you have to add them to the filter. The Spring generator has no such filter, so the Spring controllers appeared immediately while the Quarkus REST resource was silently absent. A clean build, no errors, no warnings, and no generated output. The kind of silence that costs you an hour before you think to check the pom.

The existing auth endpoints stay exactly as they are. `SocialAuthEndpointCore.callback()` still returns `AuthenticationResult` for CDI callers, MCP tools, and account-linking flows. `WebAuthnEndpointCore.registerComplete()` still returns it for credential registration. The session endpoint is an alternative path for the browser — not a replacement for the server-side flow.
