---
layout: post
title: "The loop that wouldn't die"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [pages-auth, session-bridge, async, lifecycle]
series: issue-810-sessionbridge-retry-destroy
---

# The loop that wouldn't die

`SessionBridge.attemptRefresh` retries failed token refreshes with exponential backoff. The backoff is a `sleep()` call — a `Promise` wrapping a `setTimeout`. When the sleep resolves, the while loop continues, fires another fetch, and eventually either updates the session or dispatches `pages-auth-expired`.

The gap: `setTimeout` holds no reference. Once started, it cannot be cancelled. `destroy()` clears the refresh timer and removes event listeners, but it cannot reach into an in-progress sleep and stop it. When the sleep resolves on a destroyed bridge, the loop carries on regardless.

![destroy() race: before and after](images/2026-12-13-sessionbridge-destroy-race.svg)

Two bad outcomes fall out of this:

**Re-arming a dead bridge.** If the retry succeeds after destroy, `writeStoredSession` and `scheduleRefresh` run. `scheduleRefresh` sets a new `refreshTimer` on a bridge that was supposed to be gone. The bridge is now partially alive — it holds a timer that will fire again, potentially conflicting with a new bridge that replaced it.

**Evicting a new session.** On terminal failure — all retries exhausted — the loop calls `clearSession()` and dispatches `pages-auth-expired`. If a new bridge was created and a new session established in the gap between destroy and the sleep resolving, the old bridge's terminal failure evicts it. The user gets logged out of a session they didn't initiate from that bridge.

Both outcomes are lifecycle bugs, not logic bugs. The retry logic itself is correct. The problem is that the retry loop has no concept of the bridge's lifecycle.

## The fix

A `private destroyed = false` flag. Set it at the top of `destroy()`, before anything else. Check it in three places in `attemptRefresh`:

```typescript
while (!this.destroyed) {
  try {
    // ... fetch ...
    this.writeStoredSession(session);
    this.scheduleRefresh(session);
    return;
  } catch (err) {
    if (!this.destroyed && attempt < this.maxRefreshRetries && this.isRefreshRetryable(err)) {
      await this.sleep(this.refreshRetryDelayMs * Math.pow(2, attempt));
      attempt++;
      continue;
    }
    if (!this.destroyed) {
      this.clearSession();
      document.dispatchEvent(new CustomEvent('pages-auth-expired'));
    }
    return;
  }
}
```

After the sleep resolves, `attempt++; continue` runs — and then the while condition re-evaluates. `!this.destroyed` is false. The loop exits without calling anything. The residual timer from `scheduleRefresh` can't fire because `cancelRefreshTimer` already cleared it in `destroy()`. Clean exit.

The `!this.destroyed` guards inside the catch block cover a narrower race: destroy called after the sleep starts but before the loop condition re-evaluates. In practice the while condition handles it, but the inner guards make both intent and correctness explicit.

## What it doesn't fix

There is a smaller residual race: if `destroy()` is called while `fetch()` itself is in-flight (not during a sleep), the fetch completes, the success path runs inside the try block, and `writeStoredSession` and `scheduleRefresh` are called. The `destroyed` flag doesn't stop code that's already past the `while` check.

The spurious `scheduleRefresh` sets a timer that, when it fires, immediately hits `while (!this.destroyed)` and exits. The session write is to storage that is effectively orphaned. No external event fires. The damage is a redundant timer, not a user-visible failure.

Full prevention requires an `AbortController` on the fetch — the timer is then cancellable before it resolves. That's a larger change. This issue's scope is the sleep race, which is the case that actually fires in the field: a user navigates away or logs out during a retry sequence, and the in-flight state is a sleep, not a fetch.

## The tests

Two tests in `describe('destroy() during retry sleep')`, both using fake timers:

1. **Loop stops** — fake a network failure, advance timers to start the sleep, call `destroy()`, advance timers to resolve the sleep, assert that only 1 fetch was made. Before the fix: 2 fetches. After: 1.

2. **No dispatch** — fake all retries exhausted, call `destroy()` during the first sleep, advance timers, assert `pages-auth-expired` was not dispatched. Before the fix: it fires. After: silence.

Both tests confirmed the bug by failing before the fix landed.
