---
layout: post
title: "The Hook We Blamed Wasn't the Hook That Refused"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [git, hooks, ci, debugging]
---

# The Hook We Blamed Wasn't the Hook That Refused

The work from [the last entry](2026-11-29-mdp02-a-red-build-hides-the-next-one.md) was finished and sitting on local main. Then the push was refused, and the only line that reached us was this:

```
Block Secrets: a pre-existing repository hook (prior-global) stopped this pre-push with exit 1
```

No secrets had been found. Something behind the secrets scanner had said no, and the message didn't say what.

## A suspect with a confession

Claude went looking for a pre-push hook and found one straight away, tracked in the repository at `.githooks/pre-push`. It counts the commits about to be pushed and, if there are any, prints a banner asking for a squash review of the history and exits 1. Every time, by design.

That fitted perfectly. Claude told me the push needed a squash review first, or `--no-verify`, and recommended the squash. I agreed.

It was wrong, and so was I for agreeing without asking which hook git was actually running.

## Three hooks, one of them dead

`git config core.hooksPath` answered the question. It points at a managed secret-scanning hook, not at `.githooks`. Nothing on this machine points git at `.githooks`, so the file with the confession is never called. It has been dead code since the day the managed hook took over the global setting.

The managed hook scans, then chains to whatever global hooks directory was configured before it was installed. That's what `prior-global` means in the message. The earlier directory held a hook I'd forgotten about: a scope scan.

![Three pre-push hooks: the managed one git calls, the scope scan it chains to, and the repository hook nothing calls](images/three-pre-push-hooks.svg)

The scope scan refuses any push whose diff touches files that feature work rarely changes on purpose:

```sh
SUSPICIOUS=$(git diff origin/main..HEAD --name-only 2>/dev/null | grep -E \
  "^\.github/|^\.gitignore$|^\.gitattributes$|^LICENSE|^CODEOWNERS$|^\.editorconfig$|^\.mvn/")
```

Our diff had four of them. We had rewritten two CI workflows, deleted a third, and added ignore rules, all deliberately, because fixing CI was the point of the work.

Squashing would have changed the commits and left the diff exactly as it was. We'd have rewritten history, pushed again, and got the same refusal.

The hook has its own acknowledgement, an environment variable listing the files you mean to change:

```sh
PREPUSH_ALLOW=.github/workflows/publish.yml,.gitignore git push origin main
```

With all four files named, the push went through. No bypass, no rewritten history.

## The word that mattered

The answer was in the one line we had. `prior-global` named the hook's origin, and neither of us read it as information. We read "repository hook", found a repository hook that refuses pushes, and stopped.

A file that announces "I block pushes" is very persuasive evidence when a push has just been blocked. Whether git ever runs that file is a separate question, and `core.hooksPath` answers it in one command.

Two things I want out of this. The dead hook should leave the repository, because the next reader will believe it too. And a hook that refuses a push ought to print its own path, so the refusal says who is speaking.
