---
layout: post
title: "When Flat Strings Stop Being Enough"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [cognition, relational-schema, role-hierarchy, classification]
---

# When Flat Strings Stop Being Enough

The relational schema has carried a `role` field since it was first written — a plain `String` that `resolveRole` assigned from an eight-way switch on trust thresholds. Stranger, ally, mentor, tool, prey, obstacle, threat, protectee. That's the full vocabulary.

Meanwhile, `computeDriveRoleSalience` in the observation builder was matching against fifteen roles — beloved, rival, ward, family, guardian, romantic-interest, suspected-rival — none of which `resolveRole` could ever produce. The drive system was ready for a vocabulary that didn't exist. Every drive-to-role mapping was a chain of `.equals()` calls, and adding a role meant updating every consumer by hand.

The deeper problem was that `resolveRole` read only trust. A "beloved" isn't just someone you trust — it's high trust plus high intimacy. A "rival" isn't low trust — it's moderate-negative trust in a competitive context where utility is high. The signals were all there on `RelationalSchema` (trust, intimacy, utility, powerAsymmetry), but the state machine ignored three of four.

## The hierarchy

I wanted two things: a way to query roles by category ("give me everyone adversarial") and a way for the classifier to degrade gracefully when signals don't match a specific leaf. If someone shows authority cues but doesn't quite match "mentor" or "guardian," they should classify as "authority-figure" — not fall all the way back to "stranger."

A tree with functional tags solves both. The tree gives you the fallback path and the is-a queries. The tags give you the cross-cutting functional queries that drives actually need.

![Role hierarchy tree with functional tags](images/role-hierarchy-tree.svg)

The tags are what `computeDriveRoleSalience` cares about. "Protectable" maps to the protection drive. "Adversarial" maps to scheming. The old code listed roles by name — the new code asks `hierarchy.hasTag(role, "protectable")`, and any role tagged protectable activates the drive. Adding a new role with the right tags wires it into the drive system automatically.

## The classifier

Replacing the hand-coded switch was the interesting part. The old `resolveRole` was a state machine — transitions gated by trust thresholds, eight cases, explicit wiring. The new classifier needed to handle fifteen roles across four signal dimensions without an explosion of transition rules.

Three principles guided the design:

Roles are sticky. Once you categorise someone as a mentor, you don't reclassify them every interaction. The classifier gives the current role a stickiness bonus in the scoring — it has to be beaten, not just matched.

But stickiness can't block upgrades. If someone you classify as "ally" develops deep intimacy, they should become "beloved" without the stickiness bonus trapping them. The fix: score by tightness — `condCount / (1 + totalOvershoot)` — where overshoot measures how far signals exceed each threshold. More-specific roles with tighter fits outscore less-specific ones, even with the stickiness bonus.

And adversarial roles require recovery through stranger. The old code routed obstacle→stranger and threat→stranger explicitly. I kept that constraint: when an adversarial role's conditions no longer hold, the classifier returns "stranger" directly. No skipping to ally. Trust asymmetry — losses larger than gains — is too important to let the classifier optimise away.

## What changed in practice

The whole thing loads from a YAML file on the classpath, following the same pattern as the CAPS topology. Each role declares its parent, tags, and signal conditions. The classifier evaluates candidates by tightness, tag proximity (Jaccard overlap for lateral moves, full score for tag-superset upgrades), and stickiness. Code review caught that `RelationalSchemaWriter` wasn't wiring personality modifiers into the new classifier — fixed before the wrap.

The consumer migration was mechanical: six string-equality chains in `computeDriveRoleSalience` became six `hasTag()` calls. The existing evolution phase tests needed updating — not because they broke, but because the richer classification produces better results. A stranger who gains both trust and intimacy now classifies as "family" or "beloved," not just "ally." That's the whole point.

The evolution phase tests that had to change are worth noting. `strangerBecomesAllyAtHighTrust` now asserts the role is an affiliate (ally, family, or beloved depending on intimacy), not specifically "ally." `preyBecomesToolNotAllyForManipulativeAgent` now asserts "stranger" — because the recovery constraint forces adversarial roles through stranger first. Both changes are correct. The old tests encoded the limitations of the old state machine, not the desired behaviour.

## What this opens up

Relationship stage resolution (`RelationshipStagePhase`) currently uses trust and familiarity but ignores role type. The `intimate` and `authoritative` tags give it a handle to differentiate — intimate relationships could follow different stage progressions than professional ones. That's future work, but the data is there now.

The richer vocabulary also means the LLM-rendered role word in shame context and drive descriptions carries more signal. "Beloved" in a shame prompt gives the model more to work with than "ally" ever did.
