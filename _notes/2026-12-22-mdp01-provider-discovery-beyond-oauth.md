---
layout: post
title: "Provider Discovery Beyond OAuth"
date: 2026-12-22
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [provider-discovery, credentials, platform-api, authentication]
---

# Provider Discovery Beyond OAuth

OAuth providers have had classpath discovery since the early authn work — drop a JSON file in `META-INF/casehub/oauth-providers/`, list it in the manifest, and `OAuthProviderDefinitionLoader` picks it up at startup. Google, GitHub, Slack, Discord all work this way. The UI reads `listProviders()` and renders a row for each one.

But not every service uses OAuth. Telegram hands you a bot token from BotFather. Twilio gives you an API Key SID and Secret. These providers had no discovery path — they couldn't appear in `listProviders()` and got no UI entry point.

![Provider discovery architecture — OAuth and token loaders merge into listProviders()](images/2026-12-22-provider-discovery.svg)

The fix separates the two concerns. `OAuthProviderDefinitionLoader` stays exactly as it is — it knows about authorization endpoints, token endpoints, identity mapping, scopes. A new `ProviderDefinitionLoader` handles everything else with a simpler schema:

```json
{
  "method": "telegram",
  "displayName": "Telegram",
  "type": "token",
  "consoleUrl": "https://t.me/BotFather",
  "consoleLabel": "BotFather",
  "instructions": "Create a bot with /newbot and copy the token"
}
```

No endpoints, no scopes, no identity mapping. Just enough for the UI to render a credential row with a link to where the user gets their token.

`AuthenticationProviderDescriptor` picks up three new fields — `consoleUrl`, `consoleLabel`, `instructions` — and `AuthenticationMethodType` gains `TOKEN`. The merge happens in `ConnectionEndpointCore.listProviders()`, which now combines descriptors from the authentication router (OAuth, WebAuthn) with the non-OAuth providers discovered at startup.

The JSON shapes are deliberately different. An OAuth provider definition has thirteen fields including identity extraction paths and token endpoint mappings. A token provider has six. Forcing both into the same schema would mean every field is optional and the type becomes a runtime discriminator instead of a structural one. Separate loaders, separate JSON, shared output type.

For downstream consumers like casehub-pages, nothing changes in the API contract — `listProviders()` returns the same `AuthenticationProviderDescriptor` list, now with additional entries. The `type` field tells the UI whether to render an OAuth connect button or a token paste field.
