---
layout: post
title: "Plugin Name Derivation and Template Match Dispatch"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [playbook, tck, parity, template-matching, plugin-scanner, yaml-core]
series: issue-669-playbook-ts-port-parity
---

# Plugin Name Derivation and Template Match Dispatch

Two more TCK gaps closed today — N8 (PluginMeta) and N9 (template match dispatch). They sit at opposite ends of the complexity spectrum. N8 is a focused utility port: derive kebab-case input keys from camelCase declarations, same as Java's `PluginScanner`. N9 is a whole subsystem: regex-compiled pattern matching with namespace-scoped dispatch and scoped variable binding.

[Previous entry: A TCK for Playbook](2026-12-07-mdp01-playbook-tck.md)

## N8 — the name derivation contract

Java's `@Plugin` annotation and `PluginScanner` solve a registration problem: a developer declares a record with camelCase fields (`myField`, `someValue`), and the scanner derives kebab-case YAML keys (`my-field`, `some-value`) automatically. The `toKebabCase` algorithm is deliberately simple — insert a hyphen before each uppercase letter after position zero, lowercase it. No special handling for consecutive uppercase runs, so `myHTTPServer` becomes `my-h-t-t-p-server`. Consistent, predictable, and identical to what the annotation processor generates at compile time.

The TS port needed three things: a `toKebabCase` function matching the Java algorithm exactly, a `PluginMeta` interface standing in for `@Plugin` annotation fields, and a `scanPlugin` function that takes a metadata object and produces a `CatalogEntry` with kebab-case keys. The contract is small but the parity constraint is strict — both runtimes must derive the same keys from the same input names, or cross-runtime playbooks break silently.

## N9 — template match dispatch

This one was more interesting. The issue referenced `UnifiedTemplateRegistry` and `MatchCompiler`, but neither existed in the local platform checkout. Claude dug through the remote branch and found the whole module family — `template-registry-api`, `template-registry`, `template-registry-nlp-svo`, `template-registry-llm`, `template-registry-jpa`, `template-registry-mf2`. It had landed on `origin/main` but the slot's local checkout was behind.

The system extends the `match` step with a second mode. The existing value mode compares a scrutinee against literal, structural, or wildcard patterns:

```yaml
- match: ${var.state}
  cases:
    - when: active
      log: "is active"
```

Template mode matches free-text input against regex-compiled patterns registered in named namespaces:

```yaml
- match:
    namespace: greetings
    input: ${var.text}
    on:
      greet:
        - log: "hello ${greet.name}"
    unmatched:
      - log: "did not understand: ${_tmatch.input}"
```

The `namespace` key inside the match value is what distinguishes template mode from value mode. The Walker detects it and produces a `TemplateMatchSpec` instead of the usual `cases` list. The evaluator resolves the input expression, calls `registry.match(namespace, input)`, and dispatches to the named handler with scoped variables — `${greet.name}` for matched fields, `${_tmatch.namespace}` and `${_tmatch.template}` for metadata.

![Template match dispatch layers](images/template-match-dispatch-layers.svg)

## The regex compiler

`RegexTemplateCompiler` converts patterns like `hello ${name}[ from ${city}]` into JavaScript `RegExp` with named capture groups. The brackets mark optional segments. Variable names with dots or hyphens get sanitised for JS group name syntax (`user.name` becomes `user0DOT0name` internally, mapped back on extraction). The compiled template validates constraints — required fields, enum membership — after regex matching succeeds.

One deliberate deviation from Java: the TS compiler uses `.*?`/`.*` quantifiers instead of `.+?`/`.+`. Java's `.+` requires at least one character per variable, relying on the regex itself to enforce non-empty. The TS version uses `.*` and delegates emptiness checking to the constraint system. Practically, the difference is invisible — a required constraint rejects empty values regardless of which layer catches them. But it's worth documenting because the regex output is literally different between runtimes, and someone reading captured group behaviour will notice.

## The value-mode fix

While investigating match dispatch, I found that the existing value-mode match was missing `${match}` context binding. Java's evaluator pushes a scope allowing `${match.fieldName}` inside case bodies — the TS version didn't. The fix was a single `withObjectScope` call, but it only landed because we were already modifying `evaluateMatch` for template mode. The kind of gap that's easy to miss when both sides appear to work: existing tests didn't use `${match}` references, so nothing failed.

The TS `VariableResolver` doesn't support bare prefix references (`${match}` without a dot), so scalar scrutinee access needs `${match.fieldName}` syntax rather than Java's bare `${match}`. A resolver architecture constraint, not a parity gap in the template system itself.

## What's next

N10 — `DomainAnnotationHandler` SPI parity — is queued. Different territory: annotations, domain-specific handlers, the bridge between playbook structure and application-tier behaviour. The TCK gaps are getting progressively more architectural as they move up the N-sequence.
