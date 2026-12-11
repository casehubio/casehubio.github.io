---
title: "OAuth providers: config, not code"
date: 2026-12-11
entry_type: note
subtype: log
projects:
  - casehubio/platform
---

We started the session adding a Slack OAuth provider. The pattern was clear — extend `AbstractOAuthAuthenticationProvider`, override three methods, wire it in `AuthnBeans`, done. Identical to how Google, GitHub, and Apple were built.

Then I looked at what we'd just shipped and asked the obvious question: does every connector that needs authentication really need its own Java class? OAuth is a standard. The authorisation flow, token exchange, and challenge lifecycle are identical across providers. What actually differs is three URLs and a JSON path expression for extracting the user's identity from the response.

GitHub returns `{"id": 12345}` at the top level. Slack nests it: `{"user": {"id": "U12345"}}`. Google offers an id_token you can parse locally without hitting the userinfo endpoint. The structural difference is real but shallow — a dot-path expression like `user.id` handles the nesting, and `String.valueOf()` handles numeric IDs.

So we refactored. `ConfigurableOAuthAuthenticationProvider` takes a `ProviderDefinition` record — endpoints, scopes, display name, and an `IdentityMapping` with dot-path expressions for extracting `externalId`, `email`, and `name` from whatever JSON the identity endpoint returns. Three bespoke classes became one, net -357 lines.

![OAuth provider architecture — before and after](images/2026-12-11-oauth-provider-architecture.svg)

Google stays as a thin subclass. It has two genuinely custom behaviours: parsing the `id_token` JWT locally (avoiding an HTTP round-trip when `openid` scope returns one), and injecting `access_type=offline` with `prompt=consent` for incremental consent flows. These don't generalise — they're Google-specific protocol extensions. Apple stays bespoke too, for a different reason: it generates a JWT `client_secret` from a private key on each token request.

The final step was making providers discoverable. Each connector JAR ships a JSON file at `META-INF/casehub/oauth-providers/<name>.json` listing its endpoints, scopes, and identity mapping. A manifest file at `META-INF/casehub/oauth-providers.list` registers the provider name. At startup, `OAuthProviderDefinitionLoader` scans the classpath, finds every manifest across all JARs, loads the definitions, and merges them with deployment-specific credentials from app config.

The result: adding Discord as an OAuth provider is now a 15-line JSON file and a one-line manifest entry in a connector JAR. No Java. No platform changes. Drop the JAR on the classpath, add your `client-id` and `client-secret` to config, and the provider registers itself.

The boundary is clean: connectors own the "what" (how to talk to Discord), deployers own the "where" (their client credentials). Platform provides the engine and the discovery mechanism. When we move provider definitions out of platform into their connector repos, it's a file move — not a code migration.
