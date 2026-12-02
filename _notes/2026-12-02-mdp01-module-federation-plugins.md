---
layout: post
title: "Filling the Plugin Gap with Module Federation"
date: 2026-12-02
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [plugins, module-federation, webpack, lit, architecture]
series: issue-92-module-federation-plugins
---

# Filling the Plugin Gap with Module Federation

The Pages plugin architecture had a hole in the middle. Tier 1 — direct imports — gives you zero latency but requires build-time coordination: your component ships inside the host bundle. Tier 3 — iframes — gives you full isolation but every plugin bundles its own copy of Lit, echarts, and everything else. A plugin that should be 15KB ends up at 500KB because it can't share dependencies with the host.

Tier 2 fills that gap. Module Federation lets a plugin load at runtime from any CDN, share dependencies with the host via version negotiation, and render in the same DOM — no iframe overhead, no postMessage serialisation, no duplicate bundles.

![Three-tier plugin loading architecture](images/three-tier-plugin-loading.svg)

## Why the Migration Spec Was Wrong

The GWT-to-TypeScript migration spec designed Tier 2 around React — `MelvizComponentProps`, React error boundaries, `ComponentRegistration` with a `React.ComponentType<>` render function. But the actual runtime uses Lit web components. The activation callback creates elements with `document.createElement(tagName)`. The panel registry maps logical names to custom element tags. Everything flows through `registerPanel()` and `lookupPanel()`.

Building a React-based federation system would have required a React-to-WebComponent bridge in the runtime — an adapter layer that exists only because the spec didn't match the implementation. I scrapped that and designed Tier 2 around what the runtime actually does: a federated plugin defines a Lit custom element, calls `registerPanel()`, and the activation callback handles the rest. After loading, a federated plugin is indistinguishable from a Tier 1 host-panel.

## The Loading Sequence

The federation loader runs between YAML parsing and rendering. `loadSite()` extracts the `plugins:` key from the raw YAML object before `parsePage()` sees it, then calls `loadFederatedPlugins()` with the extracted entries. By the time the activation callback runs, every plugin's panels are registered.

```typescript
const rawYaml = yamlLoad(source);
const { federated, iframeOnly } = extractPlugins(rawYaml);
const component = parsePage(rawYaml);
for (const entry of iframeOnly) registerIframeFallback(entry.id, entry.iframe);
if (federated.length > 0) {
  pluginResults = await loadFederatedPlugins(federated, { allowedOrigins });
}
```

`init()` is called once at application startup. Each plugin gets its own `loadRemote()` call with inline remote configuration — the host doesn't need to know plugin URLs at build time. All plugins load in parallel with a per-plugin timeout (10 seconds default). If federation fails and the manifest declares an `iframe` fallback URL, the loader registers an iframe fallback element instead. If there's no fallback, it registers an error element. Either way, `registerPanel()` always gets called — the activation callback never encounters a missing panel.

## The Plugin Contract

A federated plugin exports a single `register()` function:

```typescript
export function register(): void {
  if (!customElements.get("pages-plugin-gantt")) {
    customElements.define("pages-plugin-gantt", GanttChartElement);
  }
  registerPanel("gantt-chart", "pages-plugin-gantt");
}
```

The element implements `ConfigurablePanel` and optionally `DataReceiver`. `DataReceiver` is property-based with a mutual-clearing invariant — the runtime sets `dataSet`, `loading`, and `error` as properties, not via method calls. I moved `panel-registry.ts` from `pages-runtime` to `pages-component` and exposed it via a `hosting` sub-path, so plugin authors import from `@casehubio/pages-component/hosting` without depending on the full runtime.

Shared dependencies are declared as singletons in the host webpack config — `lit`, `echarts`, `@casehubio/pages-component`, `@casehubio/pages-data`, `@casehubio/pages-viz`, `@casehubio/pages-ui-tokens`. The host's version wins. A plugin built against `lit@3.2.0` that loads in a host running `lit@3.3.3` gets the host's copy. This is the main win over iframes: the shared dependency bundle drops from megabytes to kilobytes per plugin.

## What the Scaffold Proves

The plugin authoring scaffold at `tools/create-casehub-plugin/` is a Vite project with `@module-federation/vite`. Copy the template, `npm install`, `npm run dev`, add the `remoteEntry.js` URL to your site YAML, and the plugin loads in the host app with Vite HMR. The scaffold validates the full contract end-to-end: shared dependencies negotiate correctly, `registerPanel()` works from the `hosting` sub-path, and the element receives `configure()` and `dataSet` assignments from the runtime.

The dual-tier manifest means a plugin can declare both a federation URL and an iframe fallback in the same YAML entry. The loader tries federation first. If the CDN is unreachable or the plugin's `register()` function is missing, it falls back to iframe transparently. The activation callback sees a registered panel either way.

## What This Opens Up

Third-party plugins that share the host's dependency budget. A chart plugin that uses echarts doesn't bundle its own copy. A data viewer that extends `PagesElement` gets the host's data binding, refresh timer, and resize observer for free. The plugin namespace (`pages-plugin-*`) is carved out in the web-component-strategy protocol, with `-fallback` and `-error` suffixes reserved for the loader's auto-generated elements.

The origin allowlist in the site YAML (`pluginOrigins`) means production deployments can restrict which CDNs are trusted. Development stays permissive — no allowlist means all origins are accepted.

The scaffold is minimal by design. A CLI wizard with interactive prompts is future work. What matters now is that the contract is validated and someone can build a real plugin against it.
