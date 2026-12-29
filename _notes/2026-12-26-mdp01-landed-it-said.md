---
layout: post
title: "Landed, It Said"
date: 2026-12-26
entry_type: note
subtype: diary
projects: [casehubio/quarkmind]
tags: [git, workflow, provenance]
series: issue-916-one-rule-round-corners
---

# Landed, It Said

When we close a branch we stamp it with an empty commit: `chore: branch closed — landed as b34f9bc1 on main`. It's a nice convention. You can ask git whether that commit exists and get an answer at once, without comparing any files.

The branch that sends research orders to the real StarCraft II had that stamp. Its code was not on main, and hadn't been for six weeks.

## The commit exists, just not there

Claude found it while looking through old branches for work that might still be useful. There were more. Eight stamped branches had work that main didn't have, and for six of them the commit in the stamp wasn't on main either.

The commit times tell most of the story. In the small hours of 12 November four pieces of work were finished and stamped. At 03:27 a week of main's history, 138 commits, was written again in one go, and the newest of them dates from the evening before. Whatever had landed that night was not in it.

![Work stamped as landed, then main rebuilt from the evening before](images/2026-12-26-landed-then-rebuilt.svg)

I don't know what ran at 03:27. I do know why nobody noticed: the stamps were still there. The label had been true when it was written, or close to it, and nothing ever looked at it again.

## Ids are a bad way to ask

The obvious check is whether the commit in the stamp is on main. It's wrong in both directions. One of the branches had 126 commits that main doesn't have by id, which looks like a disaster. All but a handful are there under the same title, because a rebase gives every commit a new id. Another branch named a commit that really is on main, and it had nothing to do with that branch's work.

So the question has to be about content: is what this branch changed on main, or was it at some point? Our tooling already had a function that answers it, written for archiving old clones. Run against the eight branches, it called every one of them not landed. It takes about forty seconds a branch, which is probably fine for a question you should ask after every rewrite of main, and never on the way to something else.

It isn't proof the other way. Work that was improved before it landed also comes back as missing, so somebody has to read the list.

## What it cost

I was scared by the research orders. Then we looked at who gives them. The emulator's playbooks do, and the replay reader does. The live bot doesn't research anything yet, so the translator had been dropping orders that nobody sent.

About 1,600 lines had been written a second time, because the first version couldn't be found on main. In nearly every pair the second version was the better one, which is some comfort.

What stays with me is the shape of the mistake. The emulator is held against recordings, loop by loop, because I don't trust a statement about how StarCraft II behaves until something has checked it. A branch that says it has landed is a statement of the same kind.
