---
layout: post
title: "Who Checks the Fixes"
date: 2026-12-13
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [testing, tdd, mutation-check, citations, audit, methodology]
---

# Who Checks the Fixes

The previous entry covered a wiring pass on the cognition pipeline (#1255), the guards built after it and two fix batches. The fixes were to be done by TDD, test-driven development: write the test first, see it fail, then change the code until it passes.

I asked about that twice. First: "All TDD?" Later: "Everything is still TDD? So tests prove things are wired, data propagates fully etc?"

A green test suite does not answer that. It shows that the tests pass with the fixes in place, not that any test fails without them. For the first harness and the signal trace, the evidence of failing first was a report from a subagent, a separate Claude instance given one task by the main session I talk to. The main session's own check was to install the changed modules and run them again, which only shows passing tests.

## A diff first

For the wiring commit there was a direct comparison: the long-run scenarios were run on `main` and on that commit, and their report files compared. Of 89 files, 86 were identical. The other 3 differed in text or print order only. No number changed.

So the wiring changes did not disturb the long runs. It also shows a limit. By a subagent's count, the same commit fixed wiring that made 14 cases of the previous entry's flow harness fail on `main`. No long-run number moved, so those numbers did not depend on what was fixed.

## Revert each fix

The direct way to see whether a test guards a fix is to remove the fix. Claude ran a mutation check: put the old code back for one fix, run the tests, record whether any test fails, then restore the fix. It did this for 89 production fixes in turn.

| Result | Fixes |
|--------|-------|
| A test failed | 58 |
| No test failed | 24 |
| Could not be checked: the fix is in one module and its only guard is in another | 6 |
| Could not be reverted on its own | 1 |

Of the 24, 17 fell into four groups:

- 5 settings on the factory path, where a host (the application that embeds the pipeline) gets its pipeline from default beans;
- 7 activity stamps, the records that keep a ticking agent's state from being dropped as idle;
- 3 parts of the change that delays a coping shift (the mood change from handling a strong emotion) by one tick, one cognitive step;
- 2 about personality-network descriptions reaching the prompt.

The other 7 were single cases.

The groups have something in common: a test existed close by. The switch that turns a subsystem off was tested as a configuration value, but no test built a core through the factory and checked that the subsystem was off. Two reverted activity stamps were caught and seven were not. The size of the delayed coping shift was tested; that it arrives one tick later was not. A component had a test. The path a host uses, or the other places the same fix was made, did not.

## Tests for the gaps

That left 30 fixes with no test shown to guard them: the 24, and the 6 that could not be checked. Commit `c10bc1b` added tests for 29 of them and changed no production code. A subagent reported that each new test failed with its fix reverted and passed with it restored. The main session re-ran the suites and saw them pass. It did not repeat the reverts.

The thirtieth fix is a sort whose only consumer does not depend on order. Reverting it changes nothing a test can observe, so it has no test.

Counts after that commit, all 0 failures: `cognition` 2208 tests, `mindmap-intelligence` 879, `cognitive-index` 676, `memory-seeding` 300, `cognition-api` 205, `caps-engine` 161.

## The same question for citations

Two of my standing rules: "Every issue must be based on empirical evidence and literature, with first principles." And: "we don't want hallucinations in code and citations." A hallucination is a source, author or finding that a language model writes without having seen it.

For a citation the question is the same: what was actually seen? There were two audits. The first, on 2026-11-29, had web search only. Crossref, PubMed and publisher pages were out of reach, so every judgement rested on what about 80 searches returned. The second, on 2026-12-12, could reach Crossref, OpenAlex, Semantic Scholar and arXiv and looked every entry up there. It records what was seen for each source:

| Status | Count |
|--------|-------|
| Confirmed, abstract or full text seen | 32 |
| Confirmed, bibliographic record only | 146 |
| Corrected (a real source, wrongly cited) | 28 |
| Identified by the audit | 8 |
| No record found after a real attempt | 24 |
| No such source | 0 |
| Source does not say what is claimed | 11 |

A row can carry two codes. For the 146, a record shows that the source exists; its text was not seen. For Java, the audit listed 224 distinct author-and-year strings at 438 locations in the cognitive modules, each with a status and any fix needed.

The first audit had also introduced an error. One citation gave a journal and year but no author: a 2026 paper in *BMC Psychology* on set-shifting and divergent thinking. The first audit recorded it as "Feng et al. (2026)", marked it "Confirmed" and added the name to the code and a spec. The second audit found the paper. Its authors are Fischer and colleagues, its abstract gives the same sample of 344 adolescents, and no author named Feng is on it. The audit's words: "The finding is right; the author was invented." The comment in `CognitiveDerivationEngine` now names Fischer.

It went the other way too: the second audit found records for eight items the web-search passes could not find.

In the first audit, "confirmed" meant that the details were found in a search result. In the second it means a matching record "was retrieved in this session", and each row says how much of it was seen. The rule in `CLAUDE.md` is the same: "Cite only what was seen in the session or is recorded as seen in the citation audits".

## What is still unchecked

- Everything ran on a scripted model, a stand-in that returns fixed replies. No real-model run is part of this work.
- For the first harness, the signal trace and the tests for the 29 gaps, "failed first" is a subagent's report. The main session saw passing runs.
- One fix could not be reverted on its own. The mutation check says nothing about it.
- Only the cognitive modules were run, not the whole repository's test suite. The demo application, wacky-manor, was not recompiled against these changes.
- 146 cited sources are known to exist and no more. 24 have no record.
