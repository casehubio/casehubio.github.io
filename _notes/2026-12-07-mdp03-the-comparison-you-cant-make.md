---
layout: post
title: "Positioning Lifecycle-Aware Desired State"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/casehub-ops]
tags: [documentation, desired-state, rollback, positioning]
---

# Positioning Lifecycle-Aware Desired State

The lifecycle-aware rollback epic (#256) produced 21 goal files across four domains — container, infra, compliance, deployment — each with `achieve:` and `rollback:` blocks in the same YAML. The runtime work (desiredstate#285) is still open, but the goal declarations are concrete and reviewable. Time to write the differentiation story.

The interesting problem wasn't the content. The 4-point framework — co-located lifecycle, surgical invalidation, explicit side-effect cleanup, audit trail — fell out naturally from the design spec. The interesting problem was the framing.

## The framing constraint

The natural instinct when writing a differentiation section is to point at specific tools and say "they can't do X." But that's not the right frame for a research document. CaseHub's contribution is best understood as what it adds to the field, not what's missing from other tools. The lifecycle gaps in current-generation IaC are real — implicit destroy, separate rollback artifacts that drift, no per-dependency-edge impact classification. CaseHub's `rollback:` block sitting right next to `achieve:` in the same file is a genuine architectural contribution. The question was how to position that honestly.

![Framing spectrum for same-company comparisons](images/lifecycle-aware-comparison-framing.svg)

## What the review caught

The first draft was tool-neutral — "industry-standard IaC tools" everywhere, no product names. Claude's light review caught the contradiction immediately: the existing research doc already names Terraform, Kubernetes, and ArgoCD throughout §1-§8, with a comparison table using ✅/❌ marks. Trying to be tool-neutral in just the new section would read as false modesty rather than genuine academic neutrality.

The review also caught something more important: the comparison claims were wrong. I'd written that Terraform "can't call an API during destroy" — but it can, via `provisioner "local-exec" { when = destroy }`. ArgoCD has PostDelete hooks since v2.10. Kubernetes has Finalizers for custom cleanup, not just preStop. The first draft was building a strawman while trying to avoid naming the scarecrow.

The worst finding: a fabricated class name. The spec referenced `GoalDependencyResolver` — a class that doesn't exist anywhere in the codebase. The actual implementation uses `ConsumedOutput` with `ImpactKind` (NONE/DESTRUCTIVE/CHECK). For a document claiming academic framing, citing a nonexistent implementation component is a credibility problem. The underlying concept is real and genuinely novel — but the evidence has to reference what actually exists.

## The resolution

Name the tools. Acknowledge their capabilities honestly. Mark comparison table entries as "Partial" with specific rationale, not "❌". The differentiation still holds — CaseHub's `rollback:` block is first-class and declarative where Terraform's provisioners are secondary and discouraged, ArgoCD's hooks are separate resources that can drift, and Kubernetes Finalizers require controller-side code rather than user declarations. "Better than" is a stronger position than "can't do it at all," and it's accurate.

The research doc and consumer guide ended up at different points on the specificity spectrum. The research doc names tools, acknowledges partial capabilities, includes academic citations (Guerriero et al. 2019 on IaC drift as a practitioner pain point), and distinguishes current capabilities from planned features (the rollback audit trail depends on desiredstate#286 and #288, both still open). The consumer guide uses "industry-standard IaC tools" generically — it's a practical reference for app builders, not a research document, and the reader maps to their own tooling.

## The compliance evidence

The strongest single piece of evidence is the compliance `audit-logging.yaml` goal — rollback deactivates the pipeline but deliberately does NOT delete retained audit data. That intentional asymmetry between achieve and rollback is the kind of thing you can't express in any tool that treats resource deletion as symmetric. It's also the bridge to the compliance market positioning: "baseline" mode (achieve) and "incident" mode (rollback) are both declared, both audited, both governed. That's what continuous compliance posture looks like — not point-in-time audit prep, but lifecycle-aware management where even the cleanup is a structured, auditable record.

The infra `web-server.yaml` with provider-conditional branching in rollback (`when: ${each.provider} == 'aws'`) is the second-strongest — it shows that rollback isn't just "run these steps in order" but "run the right steps for this environment." Multi-cloud cleanup declared in a single goal file.

Both are real files that shipped in the last four commits. The topology levels that will exercise them in integration tests (ops#263-265) don't exist yet — but the declarations do. I'll blog the topology levels when they're built.
