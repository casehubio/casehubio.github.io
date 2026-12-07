---
layout: post
title: "The Feature Nobody Uses"
date: 2026-12-07
entry_type: note
subtype: diary
projects: [casehubio/eidos]
tags: [roadmap, speech-acts, vocabulary, routing, a2a]
---

# The Feature Nobody Uses

Eidos has 287 closed issues, 15 vocabulary frameworks, subsumption matching, behavioral compliance, archetype derivation, and an eval harness that judges its own output. The core is mature. So what's next?

I spent this session looking at what eidos's actual consumers do with it — and the answer is sobering. Qhorus calls `AgentRegistry.find()` and `AgentSelector.select()`. That's it. All the routing signals eidos provides — `qualityHint`, `latencyHintP50Ms`, `epistemicDomains`, `modelRef` — go unused. Agency does string-exact disposition matching when vocabulary subsumption exists. Both work fine without eidos on the classpath.

The gap between what eidos offers and what consumers actually use is the biggest missed opportunity in the platform.

The internet research confirmed eidos is well-positioned technically. A2A v1.0 is now a Linux Foundation standard with 150+ member organisations. The JPAF paper uses identical parameters to eidos's Jungian model — same reinforcement delta, same four evolution types. The literature on identity drift validates the structured-identity approach. But validation without adoption is just an academic exercise.

The most interesting finding came from looking at qhorus. It has an 11-type speech act taxonomy grounded in Searle's illocutionary categories, documented in ADR-0005. QUERY, COMMAND, PROPOSE, JUDGMENT — these describe how agents communicate, and right now eidos can't distinguish between an agent that answers questions and one that renders judgments. That's a real routing failure.

The taxonomy already has the Searle hierarchy mapped. Moving it into eidos-vocab as `InteractionTypeTerm` implementing `VocabularyTerm` is a transcription job — the hard thinking is done. `specializes()` wiring comes from an existing ADR. And it immediately makes routing three-dimensional: capability × interaction type × disposition, where today it's just capability name and trust score.

The other finding worth noting: neocortex already has JPAF compensation — temporary cognitive function activation under stress with exponential decay back to baseline. The architectural split between eidos (structural identity, permanent evolution SPIs) and neocortex (cognitive mechanisms, situational deformation) is clean and correct. Nothing needs to move.

The queue now has four items. InteractionTypeTerm is first — lowest work, highest impact, and it creates the foundation for the routing facade that follows. A2A Agent Cards are queued but punted; the protocol bridge becomes more compelling once interaction types and routing signals are actually flowing through the system. The honest assessment: eidos's next wave of value comes more from consumers using what exists than from building more eidos features. InteractionTypeTerm is the exception — it's genuinely new capability, sourced from a sibling repo that already did the design work.
