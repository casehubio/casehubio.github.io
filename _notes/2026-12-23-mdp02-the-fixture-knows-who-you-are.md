---
layout: post
title: "The Fixture Knows Who You Are"
date: 2026-12-23
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [fixture, auth, credentials, jwt, oauth, pages-auth]
series: issue-459-fixture-dev-mode-auth
---

# The Fixture Knows Who You Are

The connector test fixture had a credential problem hiding behind an identity problem. Every credential operation used `actorId="system"` because `MockCurrentPrincipal` returns a fixed identity. OAuth tokens, API keys, static credentials — all stored under the same phantom user. No way to demonstrate that the platform actually partitions credentials by person.

The fix was already running in production. The chat-app solved this months ago with `casehub-pages-auth` — a library that provides `POST /dev/auth/login`, takes a name, returns a JWT. No Keycloak container, no OIDC ceremony. A `<select>` dropdown, a click, and you're alice.

![Fixture auth flow](images/fixture-auth-flow.svg)

`FixtureCurrentPrincipal` reads the JWT's `subject` claim through Quarkus `SecurityIdentity` — the same pattern `ChatAppCurrentPrincipal` uses. The dashboard now gates on authentication before loading anything, and every REST call carries a Bearer token. Switch users by picking a different name from the dropdown.

The credential stores needed more than a producer swap. The old `StaticCredentialStore` was an anonymous no-op that discarded everything. `OAuthTokenStore` wasn't wired at all — no CDI producer existed. Both now have file-backed implementations that persist as JSON under `~/.casehub/fixture/credentials/`. One file per provider per user: `static/alice/slack.json`, `oauth/bob/google.json`. Restart the fixture and your credentials are still there.

The file-per-user layout makes the partitioning visible. `ls ~/.casehub/fixture/credentials/static/` and you see `alice/`, `bob/`, `charlie/` — each with their own provider files. No query engine, no database — just the filesystem as a credential store. For a dev fixture with single-digit users and low concurrency, it's the right tool.

There was a quieter bug upstream. `OAuthConsentService.storeToken()` hardcoded `actorId="system"` when persisting OAuth tokens after a consent flow. Even with the new auth wiring, tokens stored through OAuth would have landed under the system identity. The fix was small — inject `CurrentPrincipal`, use its `actorId()` and `tenancyId()` instead of the literals — but without it the whole per-user story would have been fiction at the OAuth layer.

Two missing manifests surfaced during testing. Twilio had `auth.family: twilio` in its connector manifest but no `twilio.yaml` family file — the manifest loader logged a warning and left auth fields null. Slack had no connector manifest at all, making it invisible to the manifest-based lifecycle system. Both were quick fixes, but they're the kind of thing that only shows up when you actually try to configure connectors through the dashboard rather than hard-coding credentials in properties files.

The fixture dashboard now starts with a login overlay. Pick a user, configure some connectors, switch to another user, and their credential namespace is completely separate. It's the platform's credential isolation contract made concrete and demonstrable — not something you have to trust the code to do, but something you can see happening in front of you.
