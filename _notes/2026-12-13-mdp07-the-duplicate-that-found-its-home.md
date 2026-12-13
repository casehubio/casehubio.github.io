---
layout: post
title: "The duplicate that found its home"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [refactor, pages-auth, typescript, testing]
series: issue-805-extract-relativetime-utility
---

# The duplicate that found its home

A code review of the identity profile work (issue #795) turned up something small but irritating: `relativeTime` — a function that converts an ISO timestamp into a human-readable string like `"3h ago"` — appeared verbatim in two different files in `pages-auth`. Same logic, same variable names, same chain of `if` checks for seconds, minutes, hours, days. The only cosmetic difference was that one version used an intermediate `days` variable and the other inlined the calculation.

That kind of duplication isn't just aesthetic noise. If the formatting logic ever needs to change — adding weeks, adding locale support, handling future timestamps differently — both files need updating. And the second one is easy to forget.

![Before and after: extracting relativeTime to a shared utility](images/2026-12-13-relativetime-extraction.svg)

The fix is straightforward: `packages/pages-auth/src/utils/relative-time.ts` exports a single canonical `relativeTime`, and both `passkey-row.ts` and `static-credential-row.ts` import from it. The local definitions are gone.

## The function itself

```typescript
export function relativeTime(iso: string): string {
  const diff = Date.now() - new Date(iso).getTime();
  const seconds = Math.floor(diff / 1000);
  if (seconds < 60) return 'just now';
  const minutes = Math.floor(seconds / 60);
  if (minutes < 60) return `${minutes}m ago`;
  const hours = Math.floor(minutes / 60);
  if (hours < 24) return `${hours}h ago`;
  const days = Math.floor(hours / 24);
  return `${days}d ago`;
}
```

Nothing clever here — four bands, cascade of `if` checks. The interesting part is what the code review pointed out: none of the original tests exercised the boundary values. The band edge between "just now" and "1m ago" is at 60 seconds; between minutes and hours at 60 minutes; between hours and days at 24 hours. If the comparisons were `<=` instead of `<`, the tests would still pass.

The boundary tests fix that:

```typescript
it('returns "just now" at 59 seconds', () => { ... });
it('returns minutes at exactly 60 seconds', () => { ... });
it('returns minutes at 59 minutes', () => { ... });
it('returns hours at exactly 60 minutes', () => { ... });
it('returns hours at 23 hours', () => { ... });
it('returns days at exactly 24 hours', () => { ... });
```

Ten tests total. They're mechanical to write but they lock down the actual semantics rather than just demonstrating that the happy path works.

## Why it stays internal

`relativeTime` is not exported from `index.ts`. It's a display utility used by two primitives inside the same package — there's no case for exposing it to consumers. If another package in the monorepo needs relative time formatting down the line, that's the moment to decide where it belongs. Right now it belongs here.

The pattern worth carrying forward: when a utility is extracted from a component file, the extraction doesn't automatically make it public API. The visibility decision is separate from the consolidation decision.
