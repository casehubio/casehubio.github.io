---
title: "Wiring YAML Source to Diagram Canvas"
entry_type: note
subtype: diary
author: mdp
date: 2026-12-07
projects: [casehubio/casehub-mosaic]
series: issue-299-yaml-diagram-scroll-sync
tags: [diagram, code-editor, scroll-sync, yaml, codemirror]
status: draft
---

# Wiring YAML Source to Diagram Canvas

The case diagram adapter has always known where each node came from in the YAML — a `yamlPaths` map that pairs every node ID with its document path. The property panel uses it to edit YAML fields in-place. What it couldn't do was show you that mapping visually: click a worker node, see its YAML block highlighted in a code editor beside it.

The `pages-code-editor` component landed a few weeks ago, wrapping CodeMirror 6 with a rich `EditableText` bridge — cursor control, block highlighting, cursor change subscriptions. That was the missing piece. I wanted to wire the two together so the diagram and the YAML stay in sync: click a node, the editor scrolls to it; move your cursor in the YAML, the diagram selects the containing node.

## The Three Pieces

The design split into three classes, all in `pages-diagram-core` so any diagram type gets them for free.

**`YamlPathResolver`** is the pure utility — no DOM, no Lit. It takes a YAML string and the `yamlPaths` map, parses the document with `keepSourceTokens: true`, and uses `getIn(path, true)` to reach each CST node. The `true` flag is easy to miss: without it, `getIn` returns the plain JS value; with it, you get the AST node with its `.range` tuple — `[startOffset, valueEnd, nodeEnd]`. That's the byte positions in the source text.

The resolver builds a sorted index of these ranges. Forward lookup is straightforward: given a node ID, return the source range. Reverse lookup — given a cursor position, which node contains it — does a linear scan for the smallest containing range. With typical diagram sizes under 100 nodes, this is instant.

**`YamlSyncController`** is a Lit `ReactiveController` that mediates between the two panes. It listens for `graph:node:click` events from the diagram side and `onCursorChange` from the editor bridge, translating between coordinate systems through the resolver. A `_syncing` boolean guard prevents feedback loops — the same pattern used in the document diff viewer's scroll sync.

The cursor-to-node direction debounces at 150ms. Without it, every keystroke triggers a node lookup and selection event. The node-to-editor direction is instant — a click is discrete.

**`DiagramSourceShell`** is the container element. It slots any `DiagramBaseMixin` subclass on the left and renders a `pages-code-editor` on the right, with a draggable divider between them. The shell observes the slotted diagram's state via `slotchange` — when the diagram calls `_fullRender` or `_updateWithoutLayout`, the shell detects the new YAML and yamlPaths and rebuilds its resolver.

![Architecture: three pieces in pages-diagram-core](images/2026-12-07-yaml-sync-architecture.svg)

## The Vite Trap

The shell dynamically imports `@casehubio/pages-editor-core` to get the `EDITABLE_TEXT` symbol for accessing the code editor's bridge API. The import sits inside a try/catch — if the package isn't installed in a consumer project, the shell still renders, just without sync.

Except Vite resolves `import()` at transform time, not runtime. The try/catch never executes because the transform pipeline fails first. The fix: `/* @vite-ignore */` on the dynamic import, with the module path in a variable so Vite can't statically resolve it. A small thing, but the error message points at a missing module — not at Vite's transform — which makes it easy to chase the wrong problem.

## Keeping CodeMirror Out of the Dependency Tree

The sync controller originally imported `EditorView` from `@codemirror/view` to call `EditorView.scrollIntoView()`. That's fine in `pages-diagram-core` where CodeMirror is available, but the compiled dist ships to consumer projects that don't have it. Same Vite transform problem.

The fix was simpler than expected: `editorView.dispatch({ selection: { anchor: offset }, scrollIntoView: true })` achieves the same scroll-to-position behaviour without the static import. The shell passes a closure as a scroll callback — the controller never touches CodeMirror directly.

## What's Working

Both `casehub-diagram-with-source` and `swf-diagram-with-source` are wired up — thin wrappers that compose the existing diagram components inside the shell. The SWF adapter's nested `do`/`try`/`catch` paths were a good stress test for the resolver; its path walker produces deeply nested entries like `['do', 2, 'validateResult', 'try', 0, 'validate']`, and the CST range extraction handles them without special-casing.

One batch remains: a gallery demo with Playwright verification to confirm the visual sync works end-to-end. The infrastructure is complete; that last step is proving it feels right in a browser.
