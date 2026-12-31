---
layout: post
title: "Nine Ways of Coping Nobody Was Offered"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/neocortex]
tags: [coping, personality, reachability, ema, testing, cognitive-architecture]
---

# Nine Ways of Coping Nobody Was Offered

In November I wrote that nineteen nodes of the personality network had nothing feeding them. Ten got connections. Seven of the rest were ways of coping: denial, wishful thinking, procrastination and so on. Those I called [inert by design](2026-11-17-mdp05-the-network-that-couldnt-reach.md), because the coping step picks them with a model and the network never has to. A comment in the topology file said the same.

Nobody had checked that the coping step did pick them.

## Asking what can come out

The engine already has a test for values that are computed and never read. It had none for things that are declared and never happen. So Claude wrote one. `ReachabilityTest` throws random people at random situations, with a fixed seed and no model, and asks four questions. Does every trait move a number? Does every feeling have a live producer? Does every readiness to act? And is every way of coping named in the message the coping step receives?

What can't be reached has to be on a list, with an issue number. A gap that isn't listed fails the build, and so does a listed gap that has closed, so the list can't go stale in either direction.

The first version of that list had 21 entries: three traits, seven feelings, two kinds of readiness and nine ways of coping, out of sixteen.

![Sixteen ways of coping in five families: six named by the predictor, one only by the personality network, nine never](images/2026-12-31-coping-never-asked-for.svg)

Six could be named by the predictor and one more by the network. The nine are the seven I'd called inert, plus suppression and asking for emotional support, which do have connections in the network and never win there. Denial was in the enum, in the prompt's instructions and in the topology. No character could ever be steered to it.

## First in the list

The cause looked small. The predictor picks a family from the character's tendencies, filters it by the situation, and then does this:

```java
return Optional.of(new CopingPrediction(
        best.strategies.getFirst(), FAMILY_CONFIDENCE, best.dimension));
```

The family label was meant to say "one of these, you choose". But the strategy travelled with it, and the coping step was told that strategy was pinned. Nine ways of coping stood behind `AVOIDANCE` or another first entry and never got a turn.

Passing the whole family on would have fixed most of it. Before doing that, we read the paper the filter cites.

## The filter was backwards

The filter came from Marsella and Gratch's EMA model. High control over the situation kept only the strategies that act on intentions, and low control kept only the ones that act on beliefs and desires. I described it in November as [the core EMA insight](2026-11-16-mdp01-personality-shapes-coping.md).

It isn't what the paper says. The paper sorts strategies into those groups by what they act on. Separately, strategy by strategy, it says when each is preferred. We had taken the grouping for the condition. For four of the sixteen that gives the wrong answer:

![Four ways of coping: when the paper prefers them, against when the old filter kept them](images/2026-12-31-coping-filter-reversed.svg)

A character could resign itself to something it had plenty of control over, and never to something it could do nothing about.

## Preferred is not possible

Claude's first replacement gave each strategy its own condition from the paper. I agreed to it and asked for everything to be checked from first principles before any of it ran.

It failed that check in six places. The main one is a confusion of two words. EMA says when a strategy is *preferred*. The new rule used that to decide when a strategy was *possible*. At middling control it shut every way of reinterpreting or accepting, and most of avoidance, so nearly everybody would plan or ask for help. When we did run it, for comparison, it moved avoidant people into another family in a third of episodes.

The rule we kept asks a plainer question: is the thing this strategy acts on there? You can't resign yourself to something that's over, because nothing is left to give up. You can't shift responsibility you never had. Avoidance no longer depends on control at all, since staying away from a problem you could have solved is what makes a person avoidant. The situation closes what has nothing to act on, and the character's own tendencies choose among the rest.

If one way is left, the coping step is told to use it. If several are, it gets the list. All sixteen now reach it for somebody, somewhere.

One bug came out of the same reading. When a first attempt at coping didn't help, the next message said to choose something different and, in the same breath, pinned the strategy that had just failed. What has been tried is now left out.

## Offered, not chosen

The test shows what the coping step is told, with no model in the loop. Six of the sixteen, denial among them, are only ever offered on a first try as one of several. Whether a real model picks denial when planning isn't on the list but avoidance is, I don't know. That takes a run with a real model, and we haven't done one.

Nor does it show that a way of coping does anything once it's picked. Three of them [didn't](2026-12-31-mdp04-chosen-and-then-what.md).

The list still holds the three traits, seven feelings and two kinds of readiness. Submissiveness moves nothing. No character can be happy for someone else, because nothing appraises what happens to anybody but the character itself. Each has an issue, and the build will complain on the day one is fixed and still listed.
