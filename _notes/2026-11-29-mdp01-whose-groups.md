---
layout: post
title: "Whose Groups Are You Checking?"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/work]
tags: [workitems, spring-boot, candidate-groups, bug-fix]
---

# Whose Groups Are You Checking?

`WorkItemService.claim(id, claimantId)` has had a candidate eligibility check since `09b331ab` — if the work item specifies `candidateGroups`, the claimant must belong to one of those groups. The intent was right. The implementation checked the wrong person.

`checkCandidateEligibility` was calling `currentPrincipal.groups()` — the groups of whoever made the HTTP request — instead of resolving the claimant's groups. When a service calls `claim(id, "contract-reviewer")` on behalf of a user, the current principal is the service account. The service doesn't belong to `legal-team`. The claim fails.

The fix switches from `currentPrincipal.groups()` to `GroupMembershipProvider.groupsOf(claimantId, tenancyId)`. `GroupMembershipProvider` is a platform SPI already used by `TemplateExpander` for resolving `excludedGroups` — the infrastructure was there, it just wasn't wired into the candidate check.

![Before and after: group resolution path in checkCandidateEligibility](images/2026-11-29-group-resolution.svg)

The ripple was wider than the one-line fix. Every `@QuarkusTest` that previously set `mutablePrincipal.setGroups(Set.of("reviewers"))` was relying on the caller-groups path. Those tests now register actors explicitly: `groupMembership.addMember("reviewers", "alice")`. This is semantically clearer — the test says who belongs to what, not what the ambient principal claims to be.

A `MutableGroupMembershipProvider` in `test-support` mirrors the existing `MutableCurrentPrincipal` pattern — `@Alternative @Priority(200)`, reset between tests via `MutablePrincipalResetCallback`. The examples module gets its own `ExampleGroupMembershipProvider` that maps the scenario actors (`contract-reviewer`, `moderator-dana`, `clinic-admin`, etc.) to their candidate groups, with both `groupsOf` and `membersOf` backed by the same data.

## Sharing WorkItemApi with Spring Boot

The second fix is about reach. `DefaultWorkItemApi` in `rest/` implements the full `WorkItemApi` interface — queries, mutations, streaming — but it's a CDI bean wired into Quarkus. Spring Boot applications have no equivalent. `casehub-langchain4j`'s tool oversight gate needs `create`, `listAll`, and `addLabel` to route approval requests through WorkItems, but in a Spring Boot runtime there's no `WorkItemApi` bean to inject.

The core logic in `DefaultWorkItemApi` has no framework dependency worth mentioning — it delegates to `WorkItemOperations` and `WorkItemStore`, both SPIs in `api/`. The only Quarkus-specific parts are `getById` (needs `AuditEntryStore`) and the streaming methods (need `WorkItemEventBroadcaster`).

`WorkItemApiSupport` extracts the framework-neutral subset into `runtime-core` — a plain POJO that takes `WorkItemOperations` and `WorkItemStore` as constructor arguments. `DefaultWorkItemApi` now delegates to it for the shared methods, retaining the Quarkus-specific ones.

![Module layering: WorkItemApiSupport in runtime-core, consumed by rest/ and work-spring](images/2026-11-29-workitemapi-layers.svg)

On the Spring side, a one-method `@AutoConfiguration` in `work-spring` produces the bean when both `WorkItemOperations` and `WorkItemStore` are available, backing off via `@ConditionalOnMissingBean` if the consumer provides their own.

Both fixes share a theme: WorkItems was correct within its original Quarkus-with-caller-is-claimant boundary, but broke as the execution context widened — services claiming on behalf of users, Spring runtimes needing the same API. The fixes close those gaps without changing the domain model or the public API.
