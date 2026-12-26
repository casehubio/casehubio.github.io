---
layout: post
title: "The Plan the Codebase Corrects"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/devtown]
tags: [diff, pages-document-diff, platform-adoption, design]
series: issue-300-review-intelligence-ui
---

# The Plan the Codebase Corrects

Continued from [The Spec the Codebase Disagrees With](2026-12-26-mdp01-the-spec-the-codebase-disagrees-with.md).

The plan for Batch 5 — Code Diff — assumed three things that turned out
to be wrong. The endpoint still got built, the UI still got wired, but
every assumption needed adapting on contact with the actual code.

## Three Wrong Assumptions

The implementation plan called for `GitHubRepoApi.getContents()` to fetch
file content at specific SHAs. The method didn't exist. `GitHubRepoApi`
had exactly two methods: `getRepository` and `listContributors`. Neither
touches file content.

The fix was straightforward — add `getFileContent` as a `default` method
on the interface, calling GitHub's contents API with a `ref` query
parameter. The `default` matters: `GitHubBatchBranchClientTest` has a
`StubRepoApi` inner class. A non-default method would break it at
compile time, and fixing a test stub in another module's test file is the
kind of cross-cutting surprise that slows a session to a crawl.

The plan also assumed `PrDiff.baseSha()` and `PrDiff.headSha()` would
carry the commit references needed for before/after content. Both are
`null` in production — `GitHubPrDiffClient.fetchDiff()` passes `null`
for both. The actual refs live on `PrPayload`: `baseRef()` for the
branch name, `headSha()` for the head commit. Same data, different path.

The third assumption was subtler. The plan specified Caffeine caching via
Quarkus `@CacheName`. The project doesn't use Quarkus Cache — no
dependency, no config. `PrDiffCache` uses a plain `ConcurrentHashMap`,
so the diff endpoint follows the same pattern. The code reviewer later
caught that without `@ApplicationScoped` on the resource, the map would
be recreated per request. Fair point — JAX-RS defaults to
`@RequestScoped` in Quarkus, and a request-scoped cache is not a cache.

## The Diff Data Flow

![Diff endpoint data flow](images/2026-12-26-diff-data-flow.svg)

`DiffResource` sits between the frontend and three backend services.
`PrReviewCaseTracker` maps a case ID to a repo and PR number.
`PrDiffCache` provides the file list and patches. `GitHubRepoApi` fetches
file content at specific refs — but gracefully returns null when GitHub is
unreachable or the file is binary. The frontend gets whatever is
available: before/after content when both refs resolve, patch-only when
they don't.

The frontend wiring was cleaner. `spine-node-strategy.ts` gained a
`synthesizeDiffNodes` function that converts file entries to spine nodes.
`review-spine.ts` fetches the file list after timeline events and appends
them. `intelligence-pane.ts` adds a `diff` case that mounts
`<pages-document-diff>` and calls `loadContent` imperatively via
`updated()` with a dedup guard on the file path.

## Then: Platform Adoption

With #300 done, I moved to #301 — Operations & Integration. Four
platform capabilities to adopt: `@RequiresConfirmation` for merge safety
gates, the notification pipeline for SLA breach and review outcome
alerts, `ServiceConnectionProvider` for OAuth token management, and
`pages-auth` for credential management UI.

The contrast with #300 is striking. Where the diff endpoint required
adapting around missing APIs and null fields, the platform adoption work
is almost mechanical. The APIs exist, the SPIs are defined, the
components are built. The design decisions are about integration strategy
— layered fallback for auth migration, in-app delivery via push protocol
for notifications, settings page for the OAuth UI — not about working
around gaps.

Five quick-pick decisions, a spec, and a plan. The plan has five tasks
across four batches, each independently deployable. The hardest question
the code reviewer raised: does `@RequiresConfirmation` actually work on
MicroProfile REST client interfaces? CDI interceptors don't apply to
REST client proxies, so the annotation needs to go on the application-
layer call sites, not the client interface methods. Worth catching before
implementation starts.
