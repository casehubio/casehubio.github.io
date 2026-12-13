---
layout: post
title: "The Wrong Server"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [auth, testing, typescript, playwright, e2e]
---

# The Wrong Server

This session was supposed to be a quick verification pass before closing the auth-controller branch. It turned into a small debugging exercise and a code review catch that was more interesting than expected.

## The stale props nobody noticed

The auth controller now handles four credential operations — create, rotate, revoke, paste — each of which sets `newCredential` and `newCredentialSecret` on the attached element so the vault can display the secret to the user. The vault then emits `CREDENTIAL_SECRET_DISMISSED` when the user acknowledges and closes the dialog.

The controller was not handling that event.

The vault itself hides the secret correctly via an internal `_secretDismissed` flag. That optimistic hide works fine — you won't see the secret again. But the controller-owned props on the element were never cleared. `newCredential` and `newCredentialSecret` sat there indefinitely after dismiss.

The fix is a single case in `onTopic()`:

```ts
case AuthTopics.CREDENTIAL_SECRET_DISMISSED:
  setProp(el, 'newCredential', null);
  setProp(el, 'newCredentialSecret', null);
  return;
```

![Before and after: stale vs. cleared props on CREDENTIAL_SECRET_DISMISSED](images/2026-12-13-mdp13-credential-dismiss-fix.svg)

It was caught in code review, not by a test — because there was no test for the dismiss path. That's now fixed too: seed the element with both props set, emit the event, assert both are null.

## Two hours of tests that never ran

Before we got to the code review, we tried to run the full test suite to verify the branch. It had been running for two hours when I asked why it was taking so long.

`yarn workspaces foreach -Apt run test` runs everything — unit tests and Playwright e2e tests. The Playwright suite lives in `examples/` and spins up an http-server on port 8081 and a mock WebSocket server on port 8082. `reuseExistingServer: true` in the config means it reuses whatever is already on those ports rather than starting fresh.

Port 8081 was occupied by a Python `http.server` process from a completely unrelated project — running for 24 hours. Playwright saw port 8081 as available, skipped starting its own server, and proceeded to run tests against a server that was serving someone else's files. Every test timed out at 30 seconds. With retries, that's 60 seconds per test across 20+ spec files.

The fix is a `globalSetup.ts` that fingerprint-checks port 8081 before any test runs:

```ts
const res = await fetch("http://localhost:8081/samples.json");
const body = await res.json();
if (body.description !== "CaseHub Pages Examples Gallery") {
  throw new Error(
    "Port 8081 is in use but is NOT the pages examples server. " +
    "Kill the occupying process and retry.\n  lsof -i :8081"
  );
}
```

`samples.json` is a file only the pages examples build produces. Any other server on 8081 either 404s it or returns something with a different `description`. Either way, global setup throws immediately with a diagnostic that tells you exactly what to run to find the offending process.

The only edge case is a server that accepts the connection but never responds — in which case the fetch hangs and global setup hangs with it. `AbortSignal.timeout(5000)` would fix that, and I've noted it as a known gap.
