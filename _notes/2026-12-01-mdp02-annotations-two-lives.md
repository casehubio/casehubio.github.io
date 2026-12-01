---
layout: post
title: "One Annotation, Two Lives"
date: 2026-12-01
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [yaml-step-runtime, mcp, annotations, reflection, plugin-system]
series: issue-1033-mcp-step-generate-plugin
---

# One Annotation, Two Lives

`@GeneratePlugin` was designed for compile-time code generation. The graphql-generator APT reads it via Jandex, produces `@Plugin` records and Java source files, and disappears before the JVM starts. The annotation does its job at build time and has no runtime role.

Except it has `RUNTIME` retention. That detail turns out to be load-bearing.

The problem: `McpStepCatalogWiring` registers every `@McpDomain` operation as a flat MCP tool — `acl_canAccess`, `notifications_dismiss`. Playbooks can invoke these through the generic `mcp-call` syntax, but they get no typed outputs, no capability grouping, no subject parameter reordering. The step catalog sees them as opaque string-in, map-out tools.

The APT already knows how to produce richer step shapes from `@GeneratePlugin`. It reads the annotation's `name`, `subject`, `absorb`, `optionalParams`, and `exclude` attributes, reflects on the return type to extract output fields, and generates a `@Plugin` record with all of that baked in. The runtime step catalog does none of this — it treats every operation identically.

The fix is to replay the APT's logic at runtime. `OperationDescriptor` already carries a `java.lang.reflect.Method` reference, which means `getAnnotation(GeneratePlugin.class)` just works. We read the same annotation the APT reads, extract the same attributes, and produce the same step shape — but instead of generating Java source files, we build `PluginMeta` records that feed directly into the registration path.

![Before/after registration flow](images/generate-plugin-flow.svg)

The interesting constraint was naming. The APT's `derivePluginName` takes a domain like `connectors/voice` and a method like `speak`, strips to the last path segment, kebab-cases the method name, and produces `voice-speak`. The same method name under domain `connectors/bank` also produces `bank-speak` — no collision. But if two domains both have a `speak` method and both reduce to the same last segment, you get a name collision. The APT handles this with a two-pass approach: first pass collects all short names, second pass detects collisions and falls back to the full domain path (`connectors-voice-speak` vs `connectors-bank-speak`).

We replicated this at runtime. The `toKebabCase` method needed particular care — consecutive uppercase letters like `listHTTPMethods` must produce `list-http-methods`, not `list-h-t-t-p-methods`. The APT's version handles this by looking ahead: an uppercase character preceded by uppercase and followed by lowercase gets a hyphen inserted before it. That is the boundary between the acronym and the next word.

Return type reflection was the other piece worth getting right. When a method returns a Java record, we extract each record component as a named output parameter — `ChannelInfo(String id, String name, int memberCount)` becomes three output entries with their types mapped through the existing `mapType` logic. `List` returns produce a single `items: ARRAY` output. `void` produces nothing. The fallback for anything we can't introspect is a single `result: OBJECT` entry — safe and honest about what we don't know.

One subtlety we caught during review: `Map.copyOf()` does not preserve insertion order. Subject reordering moves a named parameter to the first position in the inputs map, but `Map.copyOf` returns a `HashMap` internally, scrambling the order. `Collections.unmodifiableMap(new LinkedHashMap<>(...))` preserves it. A test caught this — `channelId` was supposed to be first but showed up last.

The downstream consumer waiting on this is qhorus, which has 151 operations already annotated with `@GeneratePlugin`. Once this lands, those operations register as first-class named steps — `qhorus-create-channel`, `qhorus-dispatch-message` — with typed outputs that playbooks can pipe into subsequent steps. The generic `mcp-call` path still works for everything else.

An annotation designed for one lifecycle phase, repurposed for another, because someone had the foresight to set `RUNTIME` retention. Sometimes the most useful decisions are the ones nobody remembers making.
