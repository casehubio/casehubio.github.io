---
layout: post
title: "Two Generators, One Truth"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [json-schema, zod, victools, cross-repo-validation, type-safety]
series: issue-842-ts-manifest-types-ci-schema
---

# Two Generators, One Truth

The plugin manifest model lives in Java records. Pages needs TS types for the same model. The obvious approach — generate JSON Schema from Java, write matching Zod schemas in TS, compare the two — sounds straightforward until you discover that "matching" means something different to each generator.

## The contract

I decided on a schema-as-committed-contract architecture. The JSON Schema file is the shared artifact, committed to both repos. Each side validates independently against it. No cross-repo CI coupling.

![Schema contract flow](images/schema-contract-flow.svg)

victools generates the schema from Java records during `mvn test`. Zod schemas define the TS types and generate their own JSON Schema via `toJSONSchema()`. A normalization utility canonicalizes both outputs for structural deep-equal comparison. If the Zod types drift from the Java records, `yarn test` fails.

The alternative was live cross-repo CI — pages fetching the schema from platform during its build. That creates a permanent coupling between two independent CI pipelines for a model that changes rarely. The manual copy step when Java records change is proportional to change frequency: almost never.

## Where the generators disagree

The interesting problem surfaced during implementation. victools 5.0.0 and Zod 4's `toJSONSchema()` produce structurally equivalent but representationally different JSON Schema for the same logical types.

![Generator divergence](images/generator-divergence.svg)

For a nullable `PluginIdentity` field, victools produces an `anyOf` with a `$ref` pointer. Zod produces an `anyOf` with the full object definition inlined, plus `required` and `additionalProperties: false` that victools doesn't emit. Both are valid Draft 2020-12. Neither is wrong. They just can't be compared directly.

Three categories of divergence:

**Structural** — victools uses `$defs` and `$ref` for shared types. Zod inlines everything. After `$ref` resolution, these are equivalent.

**Constraint strictness** — Zod adds `required`, `additionalProperties: false`, and `propertyNames` for record key types. victools' PLAIN_JSON preset omits all three. These aren't data model differences — they're generator-level assumptions about schema strictness.

**Nullability representation** — both use `anyOf: [{type: "null"}, ...]` for nullable complex types, but victools points to a `$ref` while Zod embeds the full type definition. For simple nullable fields (`constraint: string | null`), both produce `type: ["string", "null"]` — the one case where they agree.

## The normalization function

A ~100-line pure function that canonicalizes any JSON Schema into a deterministic form, regardless of which generator produced it.

![Normalization pipeline](images/normalization-pipeline.svg)

Four transformations in sequence: inline all `$ref` pointers (eliminating the reference-vs-inline divergence), strip metadata and generator-specific constraint annotations (`required`, `additionalProperties`, `propertyNames`), canonicalize `anyOf`-with-null patterns into type arrays, then sort keys recursively.

The function is idempotent — running it twice produces the same output. This matters because the comparison runs the same normalization on both schemas. If normalization were lossy or non-deterministic, we'd get false passes or spurious failures.

The stripped keys are a deliberate trade-off. We lose the ability to detect required-vs-optional field changes through this comparison. But victools PLAIN_JSON doesn't produce `required` arrays at all, so we never had that signal. The comparison catches what matters: property existence, types, nullability, and enum values — the structural dimensions where real data model drift occurs.

## victools 5.0.0 and Jackson 3.x

The plan assumed victools 4.37.0 with Jackson 2.x. The parent POM manages 5.0.0, which pulled in Jackson 3.x with its `tools.jackson` package prefix. The existing `PlatformSchemaGenerator` in the codebase already handles this — it serializes the victools output to string and re-parses with Jackson 2.x's `ObjectMapper`. We followed the same pattern.

One surprise: `JacksonModule` is deprecated in victools 5.0.0 with a "marked for removal" warning. It compiles and works, but a future victools bump will need a replacement. Not blocking, but worth watching.

## What it catches

The deliberate mismatch tests prove the gate works. Remove a property from the committed schema — the comparison fails. Change a field's type — fails. Flip nullability — fails. Add an extra property — fails. Each failure identifies the specific diverged field, so the developer knows exactly what to fix.

What it doesn't catch: a stale committed schema in pages when the Java records change and nobody copies the updated schema over. That's the accepted trade-off of the committed-contract approach. The safety net is temporal — the first person to touch manifest types in either repo discovers the mismatch.

## The Zod side

The 11 Zod schemas mirror the Java records exactly: 3 enums, 8 object schemas, with `z.infer<>` deriving the TS types. `z.record(z.string(), z.unknown())` handles the `Map<String, Object>` fields — both generators agree on `type: "object"` for these after normalization.

One thing that matters for this codebase: `exactOptionalPropertyTypes: true` in the tsconfig. Fields that can be `null` must use `.nullable()`, not `.optional()`. The distinction matters — `.optional()` produces `T | undefined` which is a different thing from `T | null` under strict TypeScript.

The manifest types are now the foundation for the next piece of work: unifying the step catalog browser with the richer manifest model. Namespace filtering, capability search, version display — all reading from `PluginManifest` instead of the current flat `name + description + invokeKind` triples.
