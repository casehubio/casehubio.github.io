---
layout: post
title: "The Fixture Stops Carrying Its Own Bundle"
date: 2026-12-24
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [quinoa, esbuild, fixture, build-pipeline, manifest]
---

# The Fixture Stops Carrying Its Own Bundle

The connector test fixture had a 1.1MB JavaScript file checked into git. `pages-bundle.js` — an esbuild bundle of Lit, pages-data, pages-auth primitives, and status-step components — sitting in `META-INF/resources/` as a static artifact. Every `git clone` downloaded it. Every diff that touched nearby files scrolled past 29,000 lines of minified JS. It worked, but it was the kind of shortcut that gets less acceptable the longer it stays.

The fix was already proven elsewhere. Claudony, fsitrading, openclaw, and soc all use the same pipeline: Maven unpacks the `casehub-pages-npm` JAR into `.casehub-packages/`, a postinstall script symlinks `@casehubio/*` packages into `node_modules/`, and Quinoa runs esbuild during `mvn package`. The fixture just hadn't been wired up to it yet.

![Quinoa build pipeline](images/quinoa-build-pipeline.svg)

The pipeline has four stages, each in a different Maven phase. `maven-dependency-plugin` unpacks the pages-npm JAR at `initialize`. `strip-casehub-internal-deps` removes cross-references between `@casehubio/*` packages at `generate-sources` — these are workspace dependencies that break `yarn install` outside the Pages monorepo. Then Quinoa takes over: `yarn install` resolves third-party dependencies and the postinstall script symlinks the casehub packages, followed by `node esbuild.config.mjs` which bundles `bundle-entry.js` into `dist/pages-bundle.js`.

The result: 244KB minified, built fresh every time, never in git. The `casehubResolvePlugin` in the esbuild config handles the `@casehubio/*` import resolution — the same plugin claudony uses, resolving package names to their unpacked `dist/` directories.

One thing came up during the build: `pages-auth` wasn't in the `casehub-pages-npm` JAR. The pack-all script in the Pages repo iterates every non-private package, and `pages-auth` qualifies — it just hadn't been there when the JAR was last built. Rebuilding the JAR locally fixed it. The Pages repo needs a fresh publish to include `pages-auth` for CI.

## Console URLs Leave the Code

The second change was smaller but followed the same principle — data belongs in declarations, not in code.

`FixtureResource.providerInfo()` had two hardcoded maps: one mapping family IDs to developer console URLs (Google Cloud Console, Azure Portal, GitHub Developer Settings), another mapping to display labels. Five entries each, rebuilt on every request, buried in a method that shouldn't know about specific providers.

The family manifest schema already carried everything else about a provider family — OAuth endpoints, consent strategy, credential fields. Adding `console-url`, `console-label`, and `instructions` as optional fields on `FamilyDeclaration` was the natural place. Three `@JsonProperty` annotations, three YAML keys per family file, and the hardcoded maps disappear. `FixtureResource` now calls `FamilyManifestLoader.discover()` and reads the metadata from whichever family the connector belongs to.

The discord and slack entries in the old hardcoded map were dead code — both are bot-token connectors without OAuth families, so the outer `auth.oauth() != null` guard prevented the console URL logic from ever running for them. Removing the maps cleaned up something that was never reachable.

The fixture is a dev-only module, but it's also the place where the manifest-driven architecture has to prove it works end-to-end. Every hardcoded value is a gap in that proof. Five fewer gaps now.
