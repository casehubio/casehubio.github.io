---
layout: post
title: "The Supplier That Talked to Nobody"
date: 2026-12-09
entry_type: note
subtype: diary
projects: [casehubio/agency]
tags: [speech, cognition, websocket, bug-fix]
---

# The Supplier That Talked to Nobody

The avatar speech pipeline has a cognition layer — when wired, the agent perceives who it's talking to, tracks emotional state, and weaves that into the prompt. The supplier that feeds the speaker's identity to cognition was bound to the wrong object. Cognition always saw "anonymous", no matter who it identified.

The bug lived in `SpeechWebSocket.onOpen()`. When cognition was available, the method built a `SpeechSession`, captured `session::currentSubjectId` as the supplier for `wrapAssembler`, then built a *second* `SpeechSession` with the wrapped assembler — discarding the first. The supplier was a method reference to a dead object.

![Before/after: how the supplier binding changed](images/speaker-identity-binding-before-after.svg)

The pattern is a classic construction-order problem. The assembler needs the session's subject ID, but the assembler is passed to the session constructor. A circular dependency — and the original code solved it by building the session twice. The second construction broke the supplier reference silently, because Java method references capture the target at the point of creation.

The fix uses an `AtomicReference<SpeechSession>` to close the loop. The supplier lambda captures the reference holder, not the session itself. The assembler is wrapped with cognition *before* the single session is constructed. Once the session exists, the reference is set — and from that point, the supplier reads from the live session.

That would have been enough, except the field it reads was never written.

`identifySpeaker()` returns the speaker name as a local variable. `handleSpeakerIdentify()` registers the name in the speaker registry. Neither one ever set `this.identifiedSpeaker`. The field existed, `currentSubjectId()` read it, but nothing wrote to it. All three identification paths — registry match, explicit enrollment, deferred enrollment — now set the field.

One more thing: `identifiedSpeaker` wasn't `volatile`. The proactive tick thread calls `currentSubjectId()` on a virtual thread every few seconds. Without `volatile`, the write from the WebSocket IO thread might never be visible to cognition's tick path — the same category of bug, different mechanism. The fix this branch introduces would have been invisible to the proactive loop without that one-word change.

Three bugs stacked on top of each other: wrong reference, missing write, missing visibility guarantee. Each one independently sufficient to make cognition see "anonymous" forever. The kind of thing where the original code worked on main because cognition was optional and the non-cognition path never touched any of this.
