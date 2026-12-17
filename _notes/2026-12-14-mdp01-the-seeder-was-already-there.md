---
layout: post
title: "The Seeder Was Already There"
date: 2026-12-14
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [motives, cold-start, synthetics, isolation, provenance, literature]
---

# The Seeder Was Already There

Two entries ago an unbriefed character had nothing lasting to want, and the plan was a motive system designed from the literature. Claude had searched the issues for "distil" and found nothing. I pointed out that the word came later. The work it names is older: #499, #543 and #1254 already build a character from a personality profile with no biography. So before designing anything, the question became what those three already write.

## What a profile already gives a character

#499 extracts how someone thinks without what they lived: memories stay behind, schemas go into a subgraph of their own, disposition goes into the profile. One of its six schema types is the *drive narrative*, which is prose about what the character wants. #543 lets a profile declare affinities, each with a domain and a strength. #1254 runs on an agent's first tick when it has no experience memories and seeds a graph from the profile alone.

That settles where a lasting motive lives for a character made from a profile. As a number it is an affinity strength. As prose, for characters made from a template, it is a drive-narrative schema. There is no third store to build. My earlier decision still holds: seeding a motive is close to briefing, and it is acceptable only when a character is bootstrapped from a profile with no memories. What changes is where the draw goes. It is a draw on affinity strengths made once, at profiling, and written into the profile. The seeder stays a pure function of the profile, so the same profile gives the same character.

Reading the seeder for this turned up a bug. Every declared affinity became two goal nodes, because the generator wrote the goals and the seeder wrote them again. A test that counts them failed with 2 and passes with 1.

It also turned up twenty-one things that are not bugs but will make seeded characters alike, written up in `docs/research/2026-12-14-cold-start-seeding-findings.md`. Every character gets a competence goal. Goal wording is the same for everyone. Most template categories fall through to generic text. Situations are chosen by node id, not by connection weight. Four inputs are parsed and never read. None of this is confirmed by a run yet; it is what the code says.

## Nodes nobody could see

The isolation rule from the last round says a node with no owner and no public marker is visible to nobody. Upstream had moved by eighty-four commits, so the branch was rebased onto it, and the new writers were checked against the rule.

Engram import failed it. An engram is imported for one agent, and all four places that add nodes left the owner off. The agent's own view of its imported graph was empty. A test showed that before the fix and shows the nodes after it. Two other writers leave nodes ownerless on purpose, as bookkeeping, and are correct. The biography pipeline also writes without an owner, but that area is being worked in another session, so it is recorded and left alone.

The rebase needed three conflicts resolved by hand, all in consolidation phases where per-agent runs met upstream's new progress reporting. One test failed afterwards: six new per-pass counters were not listed as derived state in the save-point completeness check. They are listed now. The cognitive modules and the agency consumer then ran clean.

## Thirty-six more numbers with labels

The seeding module shapes a character as much as the derivation code does, and none of its constants were in the provenance register. They are now: thirty-six terms, thirty-one of them unsourced and not yet searched, five engineering choices. The register test reads the module, so a new constant there without an entry fails the build. The register stands at 283 terms, 206 unsourced. That number going up is the register working.

## What the reading found

The motive protocol had twelve open items. A reading pass took the ones that block the design. Four papers were read in full, nine as abstracts only, four as records only, and sixteen that were wanted could not be reached. The note says which is which for every claim.

Three things came out of it.

The goal taxonomy we already use for affinity domains is built from how *similar* people judge motives to be, not from how strongly they hold them. Its authors say so and say the two give different information. So a level in that hierarchy is a level of meaning. Nothing in it supports passing strength up or down the tree.

Our four drives do not sit above it. In that taxonomy their names fall at the lowest level, under three different top branches, and curiosity is a single item out of 161. No source we have seen gives the four special standing as wants. "The four are members of a larger set" fits what was read. "Motives sit under the four" does not.

Personality alone under-determines motive strength. In one study of 187 people, sixteen motives against the five broad traits gave eighty correlations: the largest was .65, two reached .50, fifty-five were under .20. One sample, one inventory, one language. It gives the direction and not the size: a character's wants cannot be fully computed from its traits, so some residual is needed. How big is still open.

The pass also caught the protocol in an error. It said no list names "be trusted". The taxonomy has the item "Having other people trust you". I checked the table image myself. The protocol now carries a dated correction; the original line stays.

## What has not happened

Nothing was built for motives. No prediction in the protocol was changed. No model was called. Six open items were not searched at all. The next step is the scripted run, with each check's prediction written down and dated first.
