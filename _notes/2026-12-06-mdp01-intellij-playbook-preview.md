---
layout: post
title: "Bringing the Step Viewer into IntelliJ"
date: 2026-12-06
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [intellij, jcef, step-viewer, playbook]
---

# Bringing the Step Viewer into IntelliJ

The web-based playbook split-view has been working for a few weeks — YAML editor on the left, step viewer visualization on the right, bidirectional click sync between them. The obvious next question: can we get the same experience inside IntelliJ?

The answer is JCEF — the Chromium-based browser embedded in every IntelliJ installation since 2020. IntelliJ's `TextEditorWithPreview` API gives you a split editor for free: native text editor on one side, any `JComponent` on the other. Wrap a `JBCefBrowser` in that component, point it at an HTML page that loads our step-viewer bundle, and you have a live preview panel.

## The sync protocol

The interesting part isn't rendering — it's keeping the two sides in sync. IntelliJ's editor and the JCEF browser live in different worlds. The editor is a Swing component with a `Document` model and a `CaretModel`. The preview is a Chromium instance running Lit web components. They communicate through two narrow channels:

**Editor → preview:** `executeJavaScript`. When the document changes, a debounced `DocumentListener` serializes the full YAML and pushes it to the preview via `window.updateYaml()`. When the cursor moves, a `CaretListener` calls `window.syncCursorLine()` with the logical line number. The preview looks up which step contains that line using `StepPositionScanner.findByLine()` and highlights it.

**Preview → editor:** `JBCefJSQuery`. When you click a step card in the preview, the step-viewer's existing `viewer-select` event fires. The JCEF adapter catches it, resolves the step address to a line number via `StepPositionScanner.findByAddress()`, and calls the `JBCefJSQuery` callback. The Kotlin handler receives the line number and moves the editor caret.

![JCEF sync protocol](images/jcef-sync-protocol.svg)

The 300ms debounce on document changes matches what the web split-view uses. Fast enough that the preview feels live, slow enough that you're not reparsing YAML on every keystroke.

## The bundle problem

The step-viewer package builds as an ES module library — fine for web consumption, useless for JCEF. A JCEF panel needs a single self-contained JavaScript file with no external dependencies. We added a Vite library-mode config that produces an IIFE bundle: `jcef-bundle.js`, 235KB, inlines Lit, yaml-core's Walker and scanner, and the step-viewer components. The bundle registers three `window` functions and that's it — no exports, no module system, no dynamic imports.

The Gradle build copies this bundle alongside the HTML host page into the plugin's resources, using the same pattern that already copies the LSP server bundle. `processResources` depends on both copy tasks; the plugin JAR ends up with `preview/playbook-preview.html` and `preview/jcef-bundle.js` sitting next to each other.

## What Claude caught

During code review, Claude flagged two things I'd missed. A `cachedInfos` variable in the JCEF adapter that was written to in three places but never read — dead code from an earlier design where the Kotlin side would query line info back from JS. And the `JBCefJSQuery` not being registered with IntelliJ's `Disposer`, which would leak the callback if the browser was disposed first. Both small, both the kind of thing that sits quietly until it doesn't.

## What's next

The plugin now has two capabilities: LSP intelligence for `.page.yaml` files and a split-view preview for `.playbook.yaml` files. The step-viewer renders the same visualization in both the web split-view and the IntelliJ panel, from the same component code. That's the point — one set of components, two host environments. The JCEF adapter is thin enough that adding preview support for other YAML formats would follow the same pattern.
