---
layout: post
title: "The Schema That Wasn't a Migration"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages, casehubio/platform]
tags: [plugin-manifest, extensions, content-schema, catalog-unification, typed-accessors]
series: issue-844-migrate-catalog-to-manifest
---

# The Schema That Wasn't a Migration

This was supposed to be a type migration. Replace `PlaybookCatalogEntry` with `PluginManifest`, update a few render methods, delete the old types. An afternoon's work on a well-scoped M-scale issue.

It turned into something more interesting: the manifest grew an extensibility model, and two separate catalog components dissolved into one.

## The Question That Changed Everything

The original plan mapped each `PlaybookCatalogEntry` field to a manifest location. Most were clean — `name` to `identity.name`, `voiceCommands` to `discoverability.intentPatterns`, `path` to `content.location`. But `hero`, `displayName`, and `estimated` had no manifest equivalent. They're presentational data — not identity, not capabilities, not content metadata. Where do they go?

I started with tags. Encode `displayName` as a tag, `hero-icon` as a tag. It works, but it felt wrong. Tags are flat strings. A hero card has structured fields — title, subtitle, icon. Forcing that into `hero-icon:⚡` throws away the structure.

Then the real insight landed: tutorials are playbooks. Not a different type with a different catalog — just playbooks with a content schema that adds difficulty, area, and learning-specific metadata. And if tutorials are a content schema, there could be others. An operational runbook might carry criticality and response-time fields. A compliance procedure might carry audit-trail requirements.

This meant the manifest needed a general mechanism for structured, namespaced extensions — not just a bag of tags.

## Manifest Extensions

![The extension model — namespaced structured data on PluginManifest](images/2027-01-01-extension-model.svg)

The solution: an `extensions` field on `PluginManifest`. A `Record<string, Record<string, unknown>>` — each key is an extension name, each value is a structured block obeying that extension's schema. Open-world: unknown extensions pass through unvalidated. Known extensions get typed Zod schemas with `safeParse` accessors that return `null` on invalid data, never throw.

Two schemas ship with this change:

**`playbook`** — carried by all playbook manifests. `displayName`, `category`, `triggerType`, `hero { title, subtitle, icon }`, `estimated`. This is where the presentational data lives — not as tags, but as typed fields with real structure.

**`tutorial`** — carried by playbooks that are tutorials. `difficulty` (optional, extracted from labels during migration), `area`, `contentType`. A manifest with both `extensions.playbook` and `extensions.tutorial` is a tutorial playbook.

The key decision: extension names are short (`playbook`, `tutorial`), not reverse-domain (`io.casehub.playbook`). Pre-release platform, no third parties. If third-party extensions ever appear, namespace conflict resolution is a schema-level configuration concern — import into root, assign alias prefix — not a naming convention forced onto built-in authors.

## Typed Accessors — The DX That Matters

`Record<string, unknown>` is honest about what's in the extensions map, but it's terrible to consume. Every call site would need casting: `(manifest.extensions?.tutorial as { difficulty?: string })?.difficulty`. That's the exact anti-pattern OpenAPI's `x-` extensions suffer from.

Claude ran a DX review against VS Code extension points, Kubernetes CRDs, and OpenAPI patterns. The recommendation: typed accessor functions co-located with each schema.

```typescript
export function getPlaybookExtension(m: PluginManifest): PlaybookExtension | null {
  const raw = m.extensions?.playbook;
  if (!raw) return null;
  const result = PlaybookExtensionSchema.safeParse(raw);
  return result.success ? result.data : null;
}
```

Consumers get full type safety. The manifest stays open-world. The `safeParse` is important — a `parse()` that throws would contradict the open-world design. If a manifest was authored before a field became required, the accessor returns `null` and the component degrades gracefully. The same pattern works on the Java side with `Optional<PlaybookExtension>`.

## One Catalog, Not Two

![Before and after — two components become one](images/2027-01-01-catalog-unification.svg)

`PagesPlaybookCatalog` and `PagesTutorialCatalog` were structurally near-identical: tile/list views, category/area drill-down, filter bar, search, hero cards. The differences were surface-level — which fields rendered as badges, what the grouping dimension was called. Once both types dissolved into `PluginManifest`, there was no reason to keep two components.

`PagesManifestCatalog` replaces both. It accepts `PluginManifest[]` and adapts to whatever extensions the data carries. A manifest with `extensions.playbook` gets trigger type badges. One with both `playbook` and `tutorial` gets difficulty and content type badges too. One with neither renders with `identity.name` and `discoverability.description` only — fallback display, no crash.

The grouping precedence is: `extensions.tutorial.area` first (if present), then `extensions.playbook.category`, then ungrouped. This means a mixed catalog — some playbooks, some tutorials — groups each manifest by its own natural dimension.

## The Field Mapping

![How old fields map to manifest locations](images/2027-01-01-field-mapping-flow.svg)

Some fields map to core manifest structure (blue), others to extension data (green). The interesting cases:

**voiceCommands → intentPatterns.** Voice commands are intent patterns. Collapsing them loses the distinction between exact phrases and NLP patterns, but today playbook voice commands are the only intent patterns in the system. The split can be reintroduced additively if the NLP layer ever needs it.

**difficulty (labels → extension).** `TutorialDescriptor` never had a `difficulty` field — it was convention-encoded in `labels` as `difficulty:beginner`. The migration extracts it into a typed optional field. Tutorials without the label get `undefined` and render without a difficulty badge, same as before.

**status (dropped from manifest).** `PlaybookStatus` (`idle | active | completed`) is runtime execution state, not manifest metadata. `LifecycleStatus` (`ACTIVE | DEPRECATED | SUPERSEDED`) is a different concept entirely. Runtime status reaches the catalog through a separate `statusMap` property — injected by the host, not stored in the manifest.

## Cross-Repo, Zero-Dep

The change touches both platform and pages. The zero-dep constraint on `plugin-manifest-api` meant the domain-specific extension records (`PlaybookExtension`, `TutorialExtension`) couldn't go there. They live in `plugin-catalog-core`, which already depends on `plugin-manifest-api`. The manifest API only carries the `extensions` field type — `Map<String, Map<String, Object>>`. Each consumer brings its own typed records.

The Java `PluginManifest` record gained a backward-compatible 5-arg constructor — all existing call sites across platform, engine, and desiredstate compile unchanged. The JSON Schema regeneration and CI drift detection pipeline from the earlier #842 work caught the parity issue immediately: Zod generates `"type": "object"` for optional fields, while victools generates `"type": ["object", "null"]` for nullable ones. Both mean "field can be absent." We aligned on the non-nullable representation.

What started as replacing one type with another ended up giving the manifest model its extensibility story. Any playbook can now carry any combination of structured extensions, each with its own schema, each validated at parse time, each consumable through typed accessors. The next content schema — whatever it turns out to be — is one Zod object and one accessor function away.
