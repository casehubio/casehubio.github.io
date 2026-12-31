---
layout: post
title: "Chosen, and Then What?"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [coping, goals, attention, testing, cognitive-architecture]
---

# Chosen, and Then What?

All sixteen ways of coping can now be [offered to a character](2026-12-31-mdp01-nine-ways-of-coping-nobody-was-offered.md). Before closing the issues I asked the obvious question: are they all wired up and working, or are there gaps?

There were. Being offered a way of coping is one thing. What happens after it's chosen was another, and for three of the sixteen it was nothing, or the opposite.

## Don't look at the guards

One way of coping is to stop watching a threat. The model replies with a directive to suppress it, and the directive goes to the attention section of the prompt. For a character who had decided not to think about the guards, the next prompt said:

```
What has caught your attention:
- [COPING_SUPPRESS] the guards (0.80): I would rather not know where they are
```

The section printed every signal it was given under one heading. Deciding to look closer and deciding to look away came out as the same line with a different code in the brackets.

## Giving up, and still at it

The other two were about goals. Resignation drops a goal and procrastination puts one off. In November I wrote that [goal operations go to `GoalProposalOrchestrator`](2026-11-16-mdp01-personality-shapes-coping.md). They did, and that's where they stopped. The request went on a list, the next goal tick copied the list into the journal, and the character carried on with the goal it had just given up, at the same priority.

There was a second gap in front of that one. The message never said which goals the character had. The model was asked to name the goal to drop and had to guess.

![Sixteen ways of coping by what each does once chosen: thirteen worked, one did the opposite and two did nothing](images/2026-12-31-chosen-then-what.svg)

## Thirty-four green tests

The day before, we'd added 34 end-to-end cases for coping, on both ways of building the pipeline, each one followed through to the next tick's mood. All of them passed.

They passed because the scripted model answered every request with a strategy, a story and three empty lists: no goal operations, no drive changes, no attention directives. The tests followed the part that worked. Filling in the lists is what showed the faults.

The scripted model now reads the goal's name out of the message it was sent. If the message doesn't list the goals, the test fails, which is the point.

## Two faults that weren't

Claude's first list of what was broken was longer than three. It said a plan never became a goal the character could see. It had searched the prompt for the goal's name, and the prompt prints the description. Then it said that caring less about something had no effect on the drive. It had tested a drive that was already at zero.

Both were caught by checking again before filing, and neither became an issue. A probe can be wrong in the same way as the code it's probing.

## What it does now

What the character looks away from has its own heading, "What you have turned your attention away from", and is left out of the list of what caught its attention, whoever else reports it. A goal given up is gone, and stays gone over a save. A goal put off is still there, listed last as "put off for now", with its number unchanged. The message lists the goals held. Public goals belong to the host, so a character can't drop one. It can't yet drop a goal written into its own descriptor either, and that one is a gap.

Asking whether it lasts turned up one more. Anything waiting for the character's attention was lost if you saved between two ticks. That's in the save now.

## Still open

Looking away lasts one tick, and so does caring less. A character who has stopped caring cares again as soon as the clock moves, which isn't what anyone means by it.

And no real model has been near any of this. Whether one picks resignation when it's on offer, and whether it copies the goal's name correctly when it does, is the next thing to find out.
