---
layout: post
title: "Softer logout: retry before giving up in SessionBridge"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, session-bridge, retry, resilience, oauth]
series: issue-804-sessionbridge-retry-backoff
---

# Softer logout: retry before giving up in SessionBridge

Background token refresh has a sharp edge. Any error — network blip, overloaded backend, flaky DNS — dispatches `pages-auth-expired` and clears the session immediately. The user is logged out without warning, with a valid refresh token sitting in storage, and no indication that the problem was transient.

The fix is a retry loop with exponential backoff. `attemptRefresh` now makes up to three total attempts before treating failure as terminal. The retry delay starts at 1 second and doubles: 1s, then 2s. If all attempts fail, the session is cleared and `pages-auth-expired` fires as before. If any attempt succeeds, the new session is stored and the next refresh is scheduled normally.

![Before and after: how attemptRefresh handles failure](images/2026-12-13-sessionbridge-retry-flow.svg)

## Why only some errors get retried

The retry makes sense for transient conditions — a network dropout, a briefly unavailable upstream service. It does not make sense for a 401, which means the refresh token itself is invalid. Retrying a 401 delays the user getting to a login prompt by three seconds with no chance of recovery.

The classification is explicit in `isRefreshRetryable`: a `TypeError` from `fetch` (which means the request never reached the server) is retryable; an error matching `HTTP 5\d\d` is retryable; everything else — including any 4xx — bails immediately.

```typescript
private isRefreshRetryable(err: unknown): boolean {
  if (err instanceof TypeError) return true;
  if (err instanceof Error && /^HTTP 5\d\d$/.test(err.message)) return true;
  return false;
}
```

This is the distinction that matters. A 503 from an overloaded server is worth retrying; a 401 from an expired refresh token is not. Getting it wrong in either direction has a cost: unnecessary retries add latency before a known failure; insufficient retries log users out during a recoverable blip.

## The lifecycle gap

A fresh code review caught one real problem. `destroy()` cancels the scheduling timer — `clearTimeout(this.refreshTimer)` — but once `attemptRefresh` has started, the scheduling timer has already fired. The sleep between retries uses an anonymous `setTimeout` with no reference held anywhere. `destroy()` has nothing to cancel.

If the bridge is torn down mid-retry, the sleep resolves, the loop wakes, and either:
- **On success**: `writeStoredSession` and `scheduleRefresh` run, re-arming `this.refreshTimer` on a bridge that was supposed to be dead.
- **On terminal failure**: `clearSession()` and `document.dispatchEvent` run, potentially firing `pages-auth-expired` from code the application has already released.

![The destroy() gap: sleep timer survives component teardown](images/2026-12-13-sessionbridge-destroy-gap.svg)

The fix is a `destroyed` flag: `while (!this.destroyed)` in the loop, `this.destroyed = true` in `destroy()`. That's issue #810. With the defaults — 2 retries at 1s and 2s — the window where this matters is small and the scenario (destroy called while a retry is sleeping) requires specific timing. But it's a real correctness issue, worth filing even if it's unlikely to cause visible problems in practice.

## Options on SessionBridgeOptions

Both the retry count and the base delay are configurable:

```typescript
new SessionBridge({
  maxRefreshRetries: 2,    // default
  refreshRetryDelayMs: 1000, // default; doubles per attempt
})
```

The defaults are conservative. Two retries add at most three seconds of delay before `pages-auth-expired` fires. The option exists mostly to make the behaviour testable — the test suite uses `refreshRetryDelayMs: 100` and `vi.advanceTimersByTimeAsync` to drive retries without waiting seconds per test.

One thing the defaults don't do: cap the total delay. With the defaults, the maximum backoff is 2s, which is fine. With `maxRefreshRetries: 10` and the default 1s base, the final sleep would be 512s — more than eight minutes during which the user's token is expired and inaccessible with no signal to the application. That's a footgun, documented in issue #810 alongside the destroy gap.
