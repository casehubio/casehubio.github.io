---
layout: post
title: "Graduating Binaries"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/engine]
tags: [optimistic-locking, risk-scoring, probability, mvel, jpa]
---

# Graduating Binaries

Two changes today that share a shape: take something binary and give it a spectrum.

## Optimistic Locking — From "Last Write Wins" to "Stale Write Fails"

CaseInstance is the central mutable aggregate in the engine. Multiple handlers
update it concurrently — action gate approvals, recovery, case start, workflow
completion. Until now, every update was a blind overwrite. If two handlers read
the same instance, modified different fields, and wrote back, the second write
silently obliterated the first. The narrow `updateLabels` method added in a
prior issue avoided the worst of this for label evaluation, but the full
`update()` path was still unprotected.

The fix is JPA `@Version` on the entity. Hibernate checks the version at flush
and throws `OptimisticLockException` on mismatch. But `@Version` alone only
catches true concurrency — two transactions flushing between each other's read
and write. The more common failure is stale reads: a handler loads an instance,
does work, then calls `update()` with a version that's already behind. To catch
that, every `update()` now compares the caller's version against the stored
version before writing.

![CaseInstance version flow across repositories](images/2026-12-31-mdp03-version-flow.svg)

The interesting part was the DataStore implementation. It already had version
tracking — `collection.update()` accepts an `OptionalInt` version parameter.
But it threw the platform's `VersionConflictException`, not the engine's domain
exception. Wrapping it in a new `StaleVersionException` unified the contract
across all four implementations (JPA, Spring JPA, InMemory, DataStore) so
callers never need to know which persistence backend is active.

The InMemory implementation needed one more fix: `updateStateAndAppendEvent()`
was storing the instance directly without `deepCopy()`. That's safe when
there's no version tracking — the caller and the store share the same object.
With version tracking, the store needs its own copy so the version check
compares against the stored state, not the caller's mutated copy.

## Risk Scoring — From "Gate or Not" to "How Risky"

`RiskDecision` was a sealed interface with exactly two variants: `Autonomous()`
and `GateRequired(reason, reversible, ...)`. Classifiers returned a binary
choice; `ChainedActionRiskClassifier` applied most-restrictive-wins. No score,
no graduation, no way to express "probably safe but worth watching."

Both variants now carry an optional `Probability riskProbability` — P(bad
outcome), from MVEL's imperfect reasoning library. The type is a
range-validated double in [0.0, 1.0] with built-in probabilistic algebra
(Bayes, conjunction, disjunction).

```java
record Autonomous(@Nullable Probability riskProbability)
    implements RiskDecision {
  public Autonomous() { this(null); }
}
```

The backward-compatible constructors keep every existing classifier working
untouched. App repos don't break — they still return `new Autonomous()` and
get `null` scores. When they're ready, they can pass a `Probability` and
participate in score-aware chaining.

![Score-aware ChainedActionRiskClassifier reduction](images/2026-12-31-mdp03-risk-scoring.svg)

The chaining evolution was careful. The binary decision still wins: a
`GateRequired` always beats an `Autonomous`, regardless of scores. Scores
are a tiebreaker — when two classifiers agree on the type (both
autonomous, or both requiring a gate), the one with the higher risk
probability takes precedence. Existing narrowing criteria (quorum,
candidate groups, expiry) rank above the score. This means adding
scores to the system changes nothing for anyone who doesn't opt in, and
for those who do, it refines rather than replaces the existing logic.

Getting MVEL onto the classpath was its own archaeology. The
`mvel3-imperfect` module was built locally but not in the parent BOM.
The parent BOM turned out to live in a separate `parent` repo, not in
the `platform` project where I first looked. Once found, adding it was
mechanical — a version-managed entry in `casehub-parent` and a
versionless dependency in `engine-api`.

Both changes land on stacked branches. The version optimistic locking
is complete and independently landable. The risk scoring stacks on top.
Neither touches the other's code — they share a philosophical shape but
not a dependency. 
