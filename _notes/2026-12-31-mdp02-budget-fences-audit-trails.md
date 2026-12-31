---
layout: post
title: "Budget Fences and Audit Trails"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [planning, dispatch, action-gate, quorum, audit, compliance]
---

# Budget Fences and Audit Trails

The planning module's dispatch budget had a subtle structural weakness — the budget was enforced inside the CAS loop, not before it. And the ActionGate subsystem was missing the metadata downstream compliance observers need. Both problems are the kind that never surface in a test suite but matter the moment a real workload hits.

## The CAS Stranding Problem

`PlanningStrategyLoopControl.filterAndIndexForDispatch` controls how many bindings get promoted to DISPATCHING or RUNNING in a single planning cycle. It iterates the candidate list, calls `tryMarkDispatching()` or `tryMarkRunning()` (compare-and-set operations on the plan item's status), and breaks when the dispatched count hits the budget.

The problem is what happens when items within the budget window don't consume a dispatch slot — a terminal item skipped because the case is still running, or a CAS that fails because a concurrent thread already promoted the item. The loop continues past the budget position, CAS-marking items that were never meant to be in scope.

![Dispatch budget pre-filter: before and after](images/2026-12-31-dispatch-budget-prefilter.svg)

The fix is structural: apply the budget as a `subList` pre-filter before the loop starts. Items beyond position N in the input list never enter the CAS phase. The loop body stays the same — it just operates on a truncated input. More conservative than backfilling, but the invariant is clean: no item beyond the budget window is ever CAS-marked, regardless of what happens inside the loop.

## ActionGate Audit Enrichment

The other half of the session was four changes to the ActionGate subsystem, all driven by the same downstream need: fsitrading's MiFID II compliance requires per-approver audit trails for multi-party trade authorization.

The gaps were small but each blocked the audit chain:

- **`approvedBy` missing from EventLog metadata** — the internal event carried it, the EventLog didn't. One field, one `ObjectNode.put()` call, but without it applications had to depend on the internal event type to get per-approver detail.

- **No quorum-specific event** — `ActionGateApprovedEvent` fired for both individual approvals and group quorum completion. Downstream observers had to guess which was which. A dedicated `ActionGateQuorumReachedEvent` fires alongside the existing event on group completion — no disambiguation heuristics needed.

- **No candidate group on the approval event** — the event carried who approved but not which group they were resolved from. MiFID II post-hoc verification needs role-separation proof: one risk officer AND one portfolio manager, not two people from the same group.

- **Hardcoded pool strategy** — `ActionGateWorkItemHandler` created multi-instance work items with `"pool"` assignment, meaning all instances shared the combined candidate group set. Two members of the same group could claim both slots. A `"per-group"` strategy on `QuorumConfig` assigns one instance per candidate group, enforcing role-partitioned quorum at the work-item level.

![ActionGate quorum event and audit flow](images/2026-12-31-action-gate-quorum-flow.svg)

The per-group strategy design is worth noting because `MultiInstanceConfig` already supports `"explicit"` assignment with pre-resolved assignees. The temptation was to resolve group members to individual users at gate creation time and use the existing strategy. But that would freeze group membership — if a risk officer joins the team after the gate is created, they'd be locked out. `"per-group"` preserves the semantic that any member of the specified group can claim their group's instance. The resolution happens at claim time, not creation time.

None of these changes are individually complex. But together they complete the audit chain from gate creation through individual approval to quorum resolution — each link carrying the metadata the next observer needs.
