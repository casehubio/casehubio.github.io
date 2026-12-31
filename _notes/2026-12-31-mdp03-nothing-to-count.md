---
layout: post
title: "Nothing to Count"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [graduation, structural-evidence, confidence, consolidation, biographical-pipeline]
---

# Nothing to Count

Five days ago I wrote that we should [stop asking LLMs how sure they are](2026-12-26-mdp02-stop-asking-llms-how-sure-they-are.md). The graduation scorer decides which experiences earn a permanent place in a character's graph, and it had been trusting the model's own confidence label. We replaced the label with two things we can count: how often the memory's entity is mentioned, and how many relationships it has. I said the scores for well-referenced entities would be comparable to before.

For Darwin they were all zero.

## A smaller Darwin

Four tests in `DarwinGestationTest` failed on the new scorer. The run graduated 68 nodes where the test wants more than 150. Nobody had seen it, because the test sources in that module had stopped compiling for an unrelated reason and the CI build never got that far.

A smaller graph could have been the point of the change. Weak evidence is supposed to be turned away. So before touching a baseline, Claude printed what the scorer was given for every memory it scored.

There were 142 of them, each with no mentions, no relationships and no entity. The structural evidence had never been worked out, not once. The scorer took "nothing to count" for "counted, and found none", and dropped every one.

## Where the entity went

The commit message says these memories were about no entity. That's what the scorer saw. It isn't what the file says.

![Of 142 memories, all say whom they are about and 124 name others involved; none had an entity the scorer could see](images/2026-12-31-nothing-to-count.svg)

Every one of the 142 says whom it's about. The import treats that field as structure and doesn't pass it on. The generation pipeline doesn't set it either. Life events loaded from a template do carry it, and so does anything the character lives through. The scorer had something to count for those, and nothing for a past extracted from a biography.

Passing it on wouldn't rescue much. In 138 of the 142 the subject is Darwin himself, under three different names. Counting how often a biography of Darwin mentions Darwin tells you nothing about any one memory.

The useful names are in another field. 124 of the memories list others involved: FitzRoy, Emma, Hooker, HMS Beagle. The import carries that list, and the phase counts the names in it. Then the lookup asks only for the subject.

## The fix, and what it costs

The fix that went in is small. When there is no entity and nothing has been counted, the memory's own confidence stands in, or 0.5 if it has none. Absent isn't zero. The Darwin run is back to about 200 graduated nodes and no baseline was changed.

But that confidence is the label I'd just argued against. For an extracted past, the scorer is back to asking the model how sure it is.

It isn't a demanding question either. Those 142 memories score between 0.5 and 0.98 and the threshold in that run is 0.3, so all of them pass. The structural scorer kept nothing and this one keeps everything. Neither is choosing.

The argument in that post stands. What the change lacked was a look at one real memory going in. The unit tests handed the scorer its counts, so they showed the formula was correct and couldn't show that the counts never arrive.

## What's open

The obvious next step is to score a memory on the others it names. That has a problem of its own. A count says how often somebody comes up, and nothing about whether what's said of them is true. The [pipeline audit](2026-12-22-mdp01-the-pipeline-audit.md) had already pointed at the same bias: Darwin's mother dying when he was eight gets one mention, and the voyage gets dozens.

There's a smaller lesson about counting, too. The commit says 426 memories, and so did the issue until today. Surefire runs a failing test class three times, and the first tally added the three runs together. It's 142, which came out only when the number was checked for this post.
