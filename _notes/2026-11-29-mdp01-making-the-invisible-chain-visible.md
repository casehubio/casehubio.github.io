---
layout: post
title: "Making the Invisible Chain Visible"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/casehub-mosaic]
tags: [diagram, data-flow, animation, case-definition]
---

# Making the Invisible Chain Visible

The case diagram already shows workers, bindings, and the capability-dispatch edges that connect them. What it doesn't show is the reactive choreography — the chain where one binding's output becomes another binding's trigger. Worker A validates a document and writes `document` to the case context. Binding B watches for `.document.validated == true` and dispatches OCR. That chain is derivable from the YAML, but until now it was invisible on the diagram.

The key insight is that `producedKeys` on a binding already declares the contract: "this binding will write these context keys." And `contextChange.filter` on another binding declares what it watches for. The chain is the intersection of those two declarations.

![Data-flow edge derivation — before and after](images/data-flow-chain.svg)

## The Algorithm

We extended `toGraph()` with a second pass over bindings. The first pass builds a map of produced keys to their source binding. The second pass scans each binding's `contextChange.filter` for references to those keys — simple string inclusion, the same approach the existing milestone condition matching already uses. When a match is found, a `data-flow` edge connects the producing binding to the consuming binding.

```typescript
const producedKeyToBinding = new Map<string, { nodeId: string; keys: string[]; capability: string }>();
for (const binding of def.spec.bindings ?? []) {
  if (!binding.producedKeys?.length) continue;
  producedKeyToBinding.set(nodeId, { nodeId, keys: binding.producedKeys, capability: cap });
}
```

The edge carries the metadata a consumer needs: which keys flow, what the trigger filter says, and both capabilities involved. Click an edge and the host app gets all of that via a `diagram:edge-inspect` pages-event.

## Marching Ants

These are the first animated edges in the graph renderer. The animation is pure CSS — `stroke-dasharray` for the dash pattern, `stroke-dashoffset` animated with `@keyframes` to march the dashes from source toward target. No JavaScript animation loop, no `requestAnimationFrame`. The negative offset direction conveys data-flow direction: dashes move the way the data moves.

```css
@keyframes data-flow-march { to { stroke-dashoffset: -20; } }
.react-flow__edge.data-flow path {
  stroke: var(--pages-accent-9, #3b82f6);
  stroke-width: 2;
  stroke-dasharray: 6 4;
  animation: data-flow-march 0.6s linear infinite;
}
```

## The Bug Claude Caught

The edge click handler was dead on arrival. I'd written it to read `payload.edge.data` — a shape that doesn't exist. The actual `graph:edge:click` event from GraphCanvas provides `{ edgeId, edgeType }`, not the full edge object. Claude caught this during code review. The handler would have silently returned on every click, and no test covered it because the integration test only verified the data pipeline, not the event wiring.

The fix looks up the edge from `this._edges` using the edgeId from the payload. Worth noting: the test gap is real. A unit test that dispatches a synthetic `graph:edge:click` CustomEvent would have caught this before review.

Chains only appear when `producedKeys` is declared — the diagram doesn't guess from JQ expressions. That's deliberate. Explicit declarations are reliable; JQ parsing is fragile and produces false positives. As definitions adopt `producedKeys`, the chains appear progressively.
