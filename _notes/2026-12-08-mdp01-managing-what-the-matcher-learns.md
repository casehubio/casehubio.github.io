---
layout: post
title: "Managing What the Matcher Learns"
date: 2026-12-08
entry_type: note
subtype: diary
projects: [casehubio/platform]
tags: [nlp, variation-corpus, spi, management-api, mcp]
series: issue-561-normalisationchain-governance
---

# Managing What the Matcher Learns

The VariationCorpus SPI was built for one thing: fast lookup on the matching hot path. A surface form goes in, a canonical form comes out, and the template matcher uses it to bridge the paraphrase cliff. Four methods — `lookup`, `register`, `variationsOf`, `size`. Zero dependencies. Thread-safe. O(1) via a reverse index.

That's the right design for a hot path. But it left a gap. Once a corpus starts learning — registering new variations as the system encounters novel phrasings — nobody can see what it learned. No way to browse the corpus, search for a surface form, check how many variations a canonical has accumulated, or remove one that was admitted incorrectly. The governance approval workflow in qhorus stages and approves candidates, but the resulting corpus is a black box.

## Two layers on one data set

The solution we landed on separates the concerns into two layers without touching the existing SPI contract.

![Two layers: hot-path SPI and management API](images/variation-corpus-layers.svg)

`ManagedVariationCorpus` extends `VariationCorpus` with management operations — `remove`, `removeCanonical`, `allCanonicals`, `search`, `lastUpdated`. Hot-path consumers still inject `VariationCorpus` and get the fast interface. Management consumers inject the extended type and get browse, search, and mutation.

A `VariationCorpusRegistry` names and discovers corpus instances. The pattern follows `ModelRegistry` and `LabelRegistry` — register by name, resolve, discover all. The management API delegates to the registry to find the right corpus, then calls management methods on it.

`VariationCorpusApi` is an `@McpDomain("variation-corpus")` interface in platform-api with eight operations: list corpora, browse variations, search, register, remove, stats, list normalisers, and normalise-preview. The graphql-generator APT produces REST endpoints at `/api/variation-corpus/*`.

## The normalise preview

Two of the eight operations aren't about corpora at all. `listNormalisers` returns descriptors for every `TextNormaliser` in the active chain — name and class. `normalise` takes raw text and returns the `NormalisedText` result: canonical form plus variants. These exist so that an operator exploring corpus behaviour can see what the normalisation pipeline does to input before it reaches the corpus. Without this, debugging a missed match means guessing what the chain produces.

## What this opens up

The obvious consumer is a corpus management UI — browse what the system learned, approve or reject individual variations, monitor corpus health. But the more interesting consumer is an LLM. An agent with access to the management API can analyze corpus contents for gaps and redundancies, export corpora, combine them across domains, or build published variation dictionaries that other NLP systems can import. The corpus stops being a private cache inside one matcher and becomes a sharable artifact.

The qhorus integration point is a one-line change: when `CorpusApprovalService` approves a candidate, it calls `registry.resolve("governance").register(canonical, variations)`. That bridges the governance approval workflow to the platform corpus — qhorus owns the review process, platform owns the data.

The reverse index in `InMemoryManagedVariationCorpus` maintains a `ConcurrentHashMap<String, String>` mapping every surface form back to its canonical, alongside the forward map. This keeps `lookup` at O(1) and makes `search` a scan of two maps rather than a nested iteration.
