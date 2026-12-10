---
layout: post
title: "The Pattern That Worked Until It Didn't"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [pagination, acl, exceptions, rest, error-handling]
---

# The Pattern That Worked Until It Didn't

Two fixes today, both the same shape: a pattern correct at one layer, broken at the boundary where two concerns meet.

## The Extra Row That Wasn't

The one-extra-row pattern for pagination is a well-known technique. Want to know if there are more results? Request `size + 1` rows from the database. If you get the extra row, there's more. Trim it off and report `hasMore = true`.

`CaseService.listCases()` used exactly this — and it was correct, as far as the database was concerned. The problem: ACL filtering happens after the query. The database returns `size + 1` rows. The ACL filter removes two of them because the current actor can't see those cases. Now you have `size - 1` rows and `hasMore = false`, when the database has plenty more rows that would pass the filter.

The error direction is what makes this worth fixing rather than documenting. `hasMore = false` when it should be `true` means the user thinks they've seen everything. They haven't. That's a data-loss UX bug — silent, invisible, and wrong in the worst way.

The fix is an over-fetch: request `size * 2 + 1` rows instead of `size + 1`. After ACL filtering, if more than `size` items survive, `hasMore` is true. If fewer survive but the database wasn't exhausted — there were more rows we didn't fetch — `hasMore` is conservatively true. Only when the database is genuinely exhausted and fewer than `size` items survive do we report `hasMore = false`.

![Pagination before and after ACL over-fetch](images/pagination-acl-overfetch.svg)

The only downside: when most remaining rows are ACL-filtered, the client might get an extra empty page before pagination ends. That's the right trade-off — an empty page is harmless, missing data is not.

One subtlety: `CaseInstanceQuery` caps at 100 rows. The fix uses `q.size()` (the capped value) rather than the requested `size * 2 + 1` to detect DB exhaustion, so the capping doesn't create a false exhaustion signal.

## The Mapper That Matched Nothing

The `IllegalStateExceptionMapper` used string matching to decide whether an `IllegalStateException` was a client error or an internal failure:

```java
return msg.startsWith("Invalid state transition")
    || msg.startsWith("Case is not in a valid state");
```

Looks reasonable. The problem: neither of those strings appears in any throw site in the codebase. The actual state-transition throws in `CaseHubReactor` say things like "Cannot cancel case in terminal state" and "Can only suspend a RUNNING case." The matcher never matched. Every ISE, including legitimate state-transition errors, fell through to 500.

This was introduced as a narrowing fix for a previous issue where all ISEs mapped to 409. The narrowing was correct in intent — not all ISEs are client errors — but the string matching was dead on arrival.

The fix is a typed exception: `StateTransitionException extends IllegalStateException`. The mapper checks `instanceof` — 409 for state transitions, 500 for everything else. No string coupling. The throw sites in `CaseHubReactor` and `CaseQueueService` now throw the typed exception, and the Spring `EngineExceptionHandler` handles it the same way.

## The Shared Shape

Both bugs share a structure: a pattern that's locally correct but fails at a boundary.

The one-extra-row pattern is correct when pagination and filtering happen at the same layer. It breaks when a filter sits between the database and the caller. The string-matching mapper is correct when the matcher and the throw sites agree on message text. It breaks when they don't — and nothing enforces that they should.

Typed exceptions and over-fetching aren't clever. They're just patterns that acknowledge the boundary exists.
