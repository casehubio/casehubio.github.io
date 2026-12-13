---
layout: post
title: "Who Should Fetch the Credential?"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, credentials, typescript, architecture, session-bridge, agent]
series: issue-813-research-agent-credential-reso
---

# Who Should Fetch the Credential?

Platform#1104 added `GET /api/credentials/resolve/{provider}` — a unified endpoint that returns the best available credential for the current user, OAuth token first, static API key second. The question was whether the pages data layer should use it to automatically forward credentials on server queries.

My initial instinct was yes. The data layer already had a provider token mechanism: `SessionBridge.providerTokenFn` calls `/api/connections/access-token/{provider}`, caches the result, and returns a function that server queries can use to inject `X-Provider-Token-{Provider}` headers. Switching to the resolve endpoint seemed straightforward — same mechanism, broader credential coverage.

It took reading the actual code paths to see why that instinct was wrong for the agent case.

## The browser isn't in the loop

The server-query path works like this: the browser sends a structured query to a backend endpoint, which proxies the actual API call to the external service. The backend already receives the user's session JWT in the `Authorization` header. The credential vault is a backend service. When the server-query endpoint needs credentials to call the GitHub API, it can call the resolve endpoint itself — it has the user's identity and vault access.

Pre-fetching credentials in the browser and forwarding them as `X-Provider-Token` headers means moving secrets vault → backend → browser → backend. The backend never needed the browser's help.

The `providerTokens` mechanism in `DataProviderConfig.serverQuery` is a dead end for this use case. It gets a `@deprecated` annotation — the forwarding logic stays until the platform server-query endpoint is enhanced to resolve credentials internally (that platform issue is now filed), but it shouldn't be extended.

For browser-direct calls to CORS-enabled external APIs, the layering is genuinely different — there's no backend in the loop, so the browser does need the credential. That path gets `provider?: string` on dataset definitions, letting the YAML author declare "this dataset needs a GitHub credential" and pages handles the fetch. That's queued separately.

![Credential resolution paths by data provider type](images/credential-paths.svg)

## Three things that actually changed

**SessionBridge endpoint switch.** `fetchProviderToken` now calls `/api/credentials/resolve/{provider}` instead of `/api/connections/access-token/{provider}`. One URL changed. The resolve endpoint is a strict superset — returns OAuth tokens as before, and now also returns static credentials. No API surface change; `providerTokenFn` works the same for callers.

**Auth-controller gaps.** When platform#1102 (static credential REST endpoints) and platform#1103 (the identity endpoint) landed, the auth-controller had no handlers for them. The topics were defined in `topics.ts`, the request and response types existed in `types/credential-record.ts`, but nothing wired them to the platform endpoints. Static credential create, rotate, revoke, and paste were all dark. Same for identity: `GET /api/identity/me` existed on the platform, but `refresh()` never called it, so the `profile` and `staticCredentials` props on attached elements were always empty.

Adding them followed the passkey handler pattern exactly: `withLoading`, the right HTTP verb, `encodeURIComponent` on IDs in URL paths, `refresh()` after any mutation. `refresh()` now fans out five calls in a `Promise.allSettled` — the original three (providers, connections, webauthn credentials) plus identity and static credentials. The original three failing is fatal; identity and static credentials failing silently, since the platform endpoints might not be reachable in all environments.

**completeOAuth cleanup.** The original implementation had a try-catch that swallowed 4xx responses from `/social-auth/callback` and fell back to emitting an `OAUTH_COMPLETE` event — a workaround written while platform#1096 was pending. Platform#1096 is closed. A 4xx now means the OAuth flow genuinely failed: bad code, expired state. Those errors should reach the user, not silently disappear. The try-catch is gone.

Claude's review after the implementation caught three test quality gaps — the beforeEach mock in the CRUD tests was returning `{}` for unmatched URLs, so after any CRUD operation, `refresh()` would try to populate `staticCredentials` with `undefined` rather than an empty list. Not a production bug, but a hole in the test coverage that would have let a real regression hide. Fixed before closing.

## Why agents care

The credential vault (#796) lets agents store API keys, bot tokens, and PATs once, then retrieve them on demand. The resolve endpoint is what makes that useful at query time. With the SessionBridge switch, any page that uses `providerTokenFn` now gets both OAuth tokens and static credentials transparently — the caller doesn't change, the endpoint returns whatever the platform considers the best credential for that provider.

The bigger win is still ahead: when the server-query endpoint resolves credentials internally, an agent that needs to query the GitHub API doesn't require any credential configuration in the page YAML at all. Store the credential in the vault once, and every server query that targets GitHub gets it. That's the shape that makes agent automation genuinely frictionless.
