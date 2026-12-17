---
layout: post
title: "One Field, Two Paths"
date: 2026-12-17
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [data-layer, credentials, oauth, security]
---

# One Field, Two Paths

The pages data layer had a gap: external data sources that need authenticated access — a GitHub API, a Discord bot endpoint, a private Elasticsearch cluster — had no way to get credentials injected automatically. The browser-fetch path made raw `fetch()` calls with whatever headers the YAML specified. The server-query path forwarded provider tokens as `X-Provider-Token-*` headers, which meant the browser had to hold tokens it didn't need for direct calls.

Both problems collapse to one field: `provider`.

```yaml
datasets:
  - uuid: github-repos
    url: https://api.github.com/repos/myorg/myrepo
    provider: github
```

When `provider` is set on a browser-fetch dataset, `BrowserFetchProvider` resolves a token via `SessionBridge.providerTokenFn()` and injects `Authorization: Bearer <token>`. When set on a server-query dataset, the provider name travels in the POST body and the platform backend resolves the credential internally using the session JWT — the browser never sees the token at all.

![Credential injection paths](images/2026-12-17-credential-injection-paths.svg)

The interesting design constraint: existing `Authorization` headers are never overridden. A YAML definition that already specifies an auth header keeps it. The `tokenFn` only fires when the header is absent. This means the `provider` field is additive — it doesn't break anything that worked before.

The server-query side has a subtler consequence. `serverQuery.providerTokens` — the old mechanism that forwarded tokens as custom headers — is now deprecated. It was wrong-layered: agents and automated workflows that compose server-side queries have no browser session and can't forward tokens. The backend holding credentials is the correct security posture, and `provider` in the request body is how it gets there.

The schema needed a refinement the first pass missed. I'd written `provider requires url` because I was thinking about browser-fetch. The reviewer caught it — `serverQuery: true` with `provider: "github"` would fail Zod validation because `url` is undefined. The fix was straightforward: `provider requires url or serverQuery`.

The same session also confirmed that Discord OAuth needs zero pages code changes. `ProviderBrandRegistry` already had Discord registered — icon, `#5865F2`, display name. `pages-login-page`, `pages-credential-management`, and `provider-status-row` are all data-driven: they render whatever the backend returns. The paste form already offered `BOT_TOKEN` as a credential type. The confirmation was writing tests that exercise Discord through each path, not writing production code.

That's the validation of data-driven design. A new provider lands on the platform side. The pages components pick it up without a single line of production code changing.agree
