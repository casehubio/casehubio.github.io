---
layout: post
title: "What the Graph Knows About Who"
date: 2026-12-29
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [pipeline, verification, darwin, observation, caps]
---

# What the Graph Knows About Who

Darwin's pipeline produces 901 nodes and 3,340 edges from a 13-passage biography. The graph is structurally healthy — 506 memories, 222 behavioural attractors, convergence in five passes. But three audit findings from the December design review needed verification against the actual data before the pipeline could be considered sound. The results split cleanly: one pass, one fail, one surprise.

## Rare events do graduate

The graduation scorer was suspected of acting as a frequency filter — promoting well-documented events while burying psychologically formative ones mentioned only once or twice. Five formative events were selected before the run: the mother's death that Darwin suppressed so completely he could barely recall it, the father's "disgrace" speech he remembered verbatim for life, McCormick's departure and the guilty relief, Fanny Owen's silent vanishing, and the "confessing a murder" letter to Hooker. Four of five graduated. Only the mother's death — mentioned in a single sentence in one passage — failed to produce a node. McCormick and Fanny Owen, each mentioned once, both generated cognitive nodes with full confidence.

The scorer isn't frequency-driven. It captures events the source material actually develops, regardless of how often they appear.

## The graph doesn't know the obscure

346 unique entity nodes split into 153 well-known (referenced in three or more memories) and 193 lesser-known. The well-known averaged 14.8 cognitive connections each. The lesser-known averaged 0.4.

![Cognitive connections by entity notability](images/2026-12-29-mdp03-cognitive-coverage-by-entity-notability.svg)

Joseph Dalton Hooker — Darwin's closest scientific confidant — registered as "lesser-known" because entity tokenisation missed three of his five memory references. Even correcting for entity resolution issues, 87.6% of lesser-known entities had zero cognitive connections.

The cause traces to `condenseInventory()`, which strips entities to `{id, name, type}` before passing them to the BioML generator. The LLM recognises "Charles Lyell" and generates beliefs, fears, and reflections about him. It sees "Alexander Burns Usborne" and generates nothing — it doesn't know who Usborne is, and the condensed inventory no longer tells it. The fix is straightforward: retain the significance description for entities below a passage-mention threshold. One sentence of context per entity, minimal token cost, potentially large coverage improvement.

## Conflict doesn't accumulate

The max-pooling concern predicted that multi-evidence behavioural patterns should produce stronger attractors than single-evidence ones. The aggregate ratio was 1.29x — marginal, sitting between the fail threshold (1.2x) and the pass threshold (1.5x). But the aggregate masks a bimodal distribution that is more interesting than the number.

Approach behaviours scale with evidence: `approach-reward` at 2.77x, `situation_selection-aversive_removal` at 2.01x, `avoidance-unpredictable_danger` at 1.88x. Conflict behaviours show the opposite: `deliberate_provocation` at 0.66x, `assert` at 0.87x, `fight` at 0.53x.

Darwin's approach patterns accumulated — six experiences reinforced `approach-reward` into the strongest approach attractor. His conflict patterns crystallised from individual moments — the slavery argument with FitzRoy, the McCormick departure. A single intense confrontation produced a stronger attractor than five moderate social challenges.

Max-pooling isn't the problem. The problem would be assuming all response categories should accumulate the same way. Whether this matters depends on what CAPS does with these weights downstream — the cognitive TCK will tell us if the conflict-response ceiling causes under-responsiveness, or if single-event crystallisation is actually the right model for someone like Darwin.
