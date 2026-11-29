---
layout: post
title: "The Tests Agreed With the Bugs"
date: 2026-11-29
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [audit, testing, yaml, routing, multi-tenancy]
---

# The Tests Agreed With the Bugs

I asked Claude to read the whole of casehub-agency and tell me what was wrong with it. Nineteen modules, a little over 100,000 lines of Java, the avatar's JavaScript client, the build.

It came back with 157 findings. The build had been green throughout.

A green build with that many defects behind it is the part worth writing down. Most of these weren't untested corners. The tests were there, and they agreed with the bug.

## Tests that could only pass

Three of them show the shape.

A negotiation can end in deadlock, and there is a termination condition that fires when it does. Nothing in the production code ever puts a negotiation into that state. The method that does it is called from tests, and only from tests.

The judgment channel is the same story. Its protocol test passes because it mocks a terminal state the projection can't produce.

The conversation orchestrator is the one I like least. Its tests built messages with a metadata header the projection didn't recognise, so no test ever folded a message into state. That is how this survived:

```java
var responseMessage = responseBuilder.build(agent, result, state);
state = projection.apply(state, responseMessage);   // folded here
observationService.publishEvent(responseMessage);
queue.add(responseMessage);                         // and again when polled
```

Every reply was applied twice. Disputes counted double, so a conversation escalated at half its configured threshold, and each agent's prompt carried every message twice.

None of this is exotic. A test that constructs its own fixture can drift from what the system produces, and then it is checking the fixture.

## An avatar that says "Silent[reason=null]"

My favourite finding is one line. The cognition layer decides on each tick whether the avatar should speak unprompted, and returns one of three things: silence, a gesture, or something to say. The adapter turned that into speech with `.map(Object::toString)`.

So when the inner life chose silence, the avatar was handed the string `Silent[reason=null]` and spoke it. When it did have something to say, it read out the record, field names included.

## Is ignoring a cancelled case a bug?

Claude flagged this one as a defect, and I didn't know whether it was.

The routing providers score a worker from past cases. A case whose outcome has weight 0.0 is skipped altogether, so a worker with one completed case and nine cancelled ones scores a perfect 1.0. That looks wrong.

The design spec turned out to have the skip written into the algorithm, with no reason given. The reason is in the scales.

![Zero means the middle on a signed scale and the floor on an unsigned one](images/zero-weight-two-scales.svg)

The engine weighs outcomes from -1 to +1 and puts a cancelled step at zero: neutral, it says nothing about the worker. Agency's case-level scale runs from 0 to 1 with a faulted case at 0.2. Count a cancellation at 0.0 there and it costs the worker more than a fault. Leaving it out is the only way to say "neutral" on that scale.

So the behaviour was right and the audit was wrong. There was still a bug next to it. The same 0.0 means "ignore" at case level and "worst possible" at step level, so a domain that configures a faulted case as 0.0 has its failures quietly dropped from the score. Statisticians call a cancelled run censored, and they are careful to say that excluding it is a choice about what you are measuring. I'd rather that choice were explicit: an outcome absent from the map is ignored, an outcome present is counted.

## Parsed is not wired

The largest group of findings had one cause. Agency has three ways to declare an orchestration pattern, and they had grown apart.

![Three front ends with three definitions today, and one canonical model as the target](images/three-front-ends-one-model.svg)

The Java builders work. The YAML compiler accepts the same pattern and compiles every agent to a placeholder that reports success with no output, so a YAML sequence completes having invoked nothing. The annotations validate at build time and then go nowhere, because the step that would act on them is reached only from tests.

Claude put the choice to me as wire it or cut it. I'm not cutting. The design has always been one canonical POJO model with the YAML front end, the Java DSL and the annotations all targeting it; what the audit found is that only one of the three ever arrived.

That gives the remaining work a test I can state in a sentence. Declare a pattern three ways, and the three must produce the same model. A front end that passes that test can't drift the way these did, and a fixture can't stand in for it.
