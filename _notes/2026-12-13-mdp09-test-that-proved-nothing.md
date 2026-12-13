---
layout: post
title: "The test that proved nothing"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/casehub-pages]
tags: [pages-runtime, auth, testing, navigation]
series: issue-809-auth-gate-navigation-test
---

# The test that proved nothing

The auth navigation gate test had been passing for months. It tested that when an unauthenticated user tries to navigate to a gated page, the navigation is blocked. The assertion: `expect(site.state.currentPage).not.toBe('private')`. Job done.

Except the test passed even when the gate did nothing. The flat YAML page layout passed to `loadSite` has no interactive container — no tabs, pills, or sidebar. `walkNavigate` looks for a DOM element with `data-component-type` matching one of the interactive types. If none exists, it returns `""` and the navigation silently no-ops. `currentPage` never becomes `'private'` because navigation never activated anything. The gate could have been deleted entirely and the test would still pass.

![Before and after: flat YAML vs tabs Component structure](images/2026-12-13-auth-gate-test-structure.svg)

The fix is to give `walkNavigate` something to work with. A `tabs`-type Component with `id="main-nav"` wraps the two pages. When navigation to `/private` is attempted, `walkNavigate` finds the container, activates the `login` slot, and `site.state.currentPage` becomes `'login'`. The assertion becomes affirmative: `.toBe('login')`.

The structural choices are deliberate:

- **`id` is required.** `walkNavigate` skips containers with no id. The id isn't cosmetic.
- **Login slot has no `page` wrapper.** The auth guard is on the `private` page component; the login slot is just content. No wrapper means no guard on the redirect target, which avoids an infinite redirect loop.
- **No YAML.** The other tests in the same describe block use YAML, but YAML flat-page notation doesn't produce an interactive container. The Component structure is the only way to get `walkNavigate` to actually navigate.

Code review caught one more gap: there's no test for the affirmative case — a user with a valid session who navigates to `/private` and lands there successfully. Without it, a regression that always redirects passes. That's filed as #811.
