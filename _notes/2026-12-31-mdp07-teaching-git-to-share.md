---
layout: post
title: "Teaching Git to Share Without Fighting"
date: 2026-12-31
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, git, concurrency, jgit, hlc, crdt, security, libp2p]
series: issue-593-gitstore-completion
---

# Teaching Git to Share Without Fighting

GitStore had a write path. It could commit files, push them to a remote, and
report itself as self-replicating. What it couldn't do was read — no fetch, no
merge, no way for peer B to see what peer A wrote. It also had no concept of
identity in its branch structure: every peer wrote to whatever branch happened
to be checked out, which meant two peers sharing a remote would trample each
other's pushes.

Two sessions gave GitStore the full lifecycle: an identity-based branch
namespace, a fetch loop with a locking model that doesn't block writers during
network I/O, push failure notifications, HLC-based conflict resolution,
CRDT reconciliation for append-only and set semantics, convergence
notification, and CDI wiring.

## Branch-Per-Peer: Eliminating Conflicts by Construction

The spec calls for each peer to write to `refs/peers/<base58-agentDid>/main` —
a branch derived from the peer's DID, encoded with Base58Btc to produce valid
Git ref components. The DID is deterministic from the peer's Ed25519 key pair,
so the branch name is stable across restarts without coordination.

![Branch-per-peer architecture](images/branch-per-peer.svg)

This is the design choice that makes APPEND and COLLECT semantics tractable on
Git. Each peer owns its branch exclusively. Push conflicts are impossible by
construction — there's nothing to race against. LAST_WRITE is the only
semantic where two peers can genuinely conflict on the same key, and that's
resolved by HLC comparison, not by Git merge.

The factory method handles branch creation at construction time. For new repos,
it creates an empty initial commit (JGit requires at least one commit before
branch creation), then creates and checks out the peer branch. For existing
repos, it creates the branch if absent and checks it out. This was originally
done inside `write()` via an `ensurePeerBranch()` helper — Claude caught the
problem when the concurrent writes test started failing intermittently. The
branch setup needed to happen once, at construction, not on every write.

## Two-Phase Fetch: The Lock That Doesn't Block

The natural instinct is a single `ReentrantLock` around all Git operations.
That works, but it couples write latency to network latency — a writer blocks
while `git fetch` waits on the remote, which could be seconds over a real
network.

The insight: `git fetch` only touches `.git/objects` and remote tracking refs.
It doesn't modify the working tree or the index. So we split the fetch into
two phases: network I/O runs without the lock, then the lock is acquired only
for the merge step (reading fetched content, writing to the working tree, firing
listeners).

![Two-phase fetch locking model](images/two-phase-fetch-locking.svg)

A write that lands between fetch and merge is safe — the merge incorporates it.
Write latency is bounded by merge time (fast, local disk operations), not by
how long the remote takes to respond.

## The JGit Push That Did Nothing

The most time-consuming debugging wasn't a logic bug — it was a silent no-op.
JGit's `git.push().setRemote("origin").call()` with no explicit refspec follows
Git's default push behaviour: push matching branches. If there's no matching
branch on the remote (which there isn't for a freshly initialised bare repo
with a hierarchical peer branch name), it pushes nothing. No error. No warning.
The `PushResult` comes back clean.

The fix was an explicit refspec:

```java
String refSpec = "refs/heads/" + peerBranchName()
               + ":refs/heads/" + peerBranchName();
git.push().setRemote("origin")
   .setRefSpecs(new RefSpec(refSpec))
   .call();
```

This is the kind of thing that burns an hour because every visible signal says
"success." The push completes, the test sleeps, the fetch runs, the read returns
null, and you're debugging the fetch path when the problem was upstream.

## HLC Conflict Resolution: Who Wrote Last?

For LAST_WRITE semantics, two peers writing the same key creates a genuine
conflict. The resolution uses Hybrid Logical Clocks — each write encodes its
HLC in the commit message: `put: config.yaml hlc=1735612345000:0`. When a peer
fetches another peer's branch, it walks the commit log to find the latest HLC
for each key, then compares.

Higher HLC wins. Equal HLC uses a DID tiebreaker — lexicographically higher DID
takes it. The comparison happens in the working copy only. We don't commit the
merge to our own branch; the peer's branch stays clean with only their own
writes. Next time anyone fetches, they see both peer branches and resolve the
same way. Everyone converges to the same winner.

![HLC conflict resolution flow](images/hlc-conflict-resolution.svg)

The quarantine path exists for the defensive case: if a commit message can't be
parsed for HLC (legacy format, corruption), the key is quarantined and
`read()` throws `CollectionConflictException`. In practice this shouldn't
happen — every write now encodes HLC. But the safety net costs nothing.

## APPEND and COLLECT: CRDTs in Git

APPEND and COLLECT don't have conflicts in the LAST_WRITE sense. Each peer's
value is a CRDT — GSet for APPEND (grow-only set), OrSet for COLLECT
(add-with-remove). `write()` deserialises the existing GSet/OrSet from the
file, adds the new element, and writes back the serialised form. On fetch,
reconciliation deserialises both local and remote CRDTs and merges them. The
merged result replaces the local working copy.

The interesting constraint: `LocalStore<String, byte[]>` takes raw bytes.
For APPEND, the bytes stored on disk aren't what the caller passed in — they're
a serialised GSet that wraps the caller's value as an element. The caller passes
`"entry-A".getBytes()` and reads back serialised GSet bytes containing
`{"entry-A"}`. This is the right tradeoff for a storage layer that owns its
own replication, but it means consumers need to understand the encoding.

## Convergence: Knowing When Everyone Agrees

A key is "converged" when no peer has changed it within a configurable
quiescence window. This matters for downstream consumers who want to act on
stable state rather than reacting to every intermediate write.

The implementation tracks `lastChangeTime` per key. The scheduled fetch
executor runs `checkConvergence()` after each cycle, firing `onConverged`
for any key unchanged beyond the window. The subtle part: `startFetching()`
now creates the executor even for local-only stores. Without a remote, there's
no fetch to do, but convergence still needs a timer to run the check.

## Three Hardening Fixes

A review of the P2P layer surfaced three boundary validation gaps.

**Path traversal on keys.** `FolderStore` and `GitStore` both resolved keys
via `directory.resolve(key)` with no validation. A key like `../../../etc/passwd`
would escape the collection directory. `StoreKeyValidator` now rejects
`..` traversal, absolute paths, and null bytes — applied via
`LocalStoreContractTest` so every store implementation inherits the checks.

**Fan-out control.** The gossip replication strategy was broadcasting every
change to all peers. For epidemic gossip with a fixed fan-out, it should select
N random peers (default 3) via the discovery provider and send to those. If
fewer than N peers are known, broadcast is the right fallback.

**Hand-rolled JSON.** `CollectionRegistry` and `ReplicatedCollectionImpl` were
building JSON payloads with string concatenation. A collection name containing
a quote would produce invalid JSON that silently corrupts the event log.
Jackson's `ObjectMapper` handles escaping correctly — and it was already on the
classpath.

## libp2p Direct Messaging: When GossipSub Can't Deliver

`Libp2pTransport.send()` was publishing to a GossipSub topic
`qhorus/channel/direct/<did>` — but no peer subscribes to its own direct topic.
Direct messages were silently lost.

The fix uses libp2p's stream multiplexing. `DirectMessageProtocol` registers
`/qhorus/direct/1.0.0` as a custom protocol handler. `send()` opens a direct
stream to the target peer, writes the serialised message, and closes.
`broadcast()` via GossipSub is unaffected.

The interesting discovery: jvm-libp2p's multistream-select negotiation leaves a
varint length prefix in the stream data. The protocol handler receives bytes
prefixed with a varint-encoded length that the framework doesn't strip. The
responder strips this prefix before deserialising — checking for the
ObjectOutputStream magic bytes to detect whether a prefix is present.

The P2P layer now has a complete transport story: JGroups for local clusters,
libp2p for internet-wide mesh, and config-driven CDI selection between them
via `casehub.qhorus.p2p.transport`.
