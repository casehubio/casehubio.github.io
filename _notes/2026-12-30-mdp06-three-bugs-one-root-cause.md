---
layout: post
title: "Three Bugs That Share a Root Cause"
date: 2026-12-30
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, concurrency, correctness, collection-registry]
---

# Three Bugs That Share a Root Cause

`CollectionRegistry` had three correctness bugs — TOCTOU race, non-deterministic UUIDs, and wrong-wins-on-replay — and all three trace back to the same design assumption: that `putIfAbsent` is enough.

The registry follows the `ChannelRegistry` pattern. A `createCollection` call checks `containsKey`, appends a `COLLECTION_CREATED` event to the control log, creates a `CollectionCreatedEvent` with `UUID.randomUUID()`, and inserts it with `putIfAbsent`. Three things go wrong.

**The TOCTOU gap.** Two threads pass `containsKey` simultaneously. Both append events to the log. Only one wins `putIfAbsent`. Result: duplicate `COLLECTION_CREATED` entries in the log for the same collection. The fix reverses the operation order — `putIfAbsent` on the map *first*, then append to the log only if the map insert won. The map becomes the synchronisation gate, not the log. This is counterintuitive in a system where the event log is the source of truth, but the map is in-memory and the log is in-memory too — they share the same lifecycle, so letting the map guard the log is safe.

**UUID instability across peers.** `parseAndRegister` created `UUID.randomUUID()` for every replayed event. The same collection gets a different identity on every peer that replays the log. The fix embeds `collectionId` in the JSON payload at creation time, extracts it during replay. For pre-fix events without the field, the UUID is derived deterministically from the entry's Merkle hash — `UUID.nameUUIDFromBytes(entry.hash().bytes())`.

**First-seen wins instead of lowest-HLC wins.** When two peers create a collection with the same name concurrently, the spec says the lower HLC timestamp is authoritative. The original code used `putIfAbsent`, which kept whichever event the replay encountered first. For events within a single log, `causalOrder()` already sorts concurrent creates by HLC — so this mostly worked. Where it broke: replaying a remote log into a registry that already had a locally-created entry. The local entry stayed regardless of its HLC. The fix replaces `putIfAbsent` with `compute`, comparing HLC timestamps and keeping the lower one.

All three bugs, one line each. `putIfAbsent` is atomic but it isn't a correctness guarantee — it doesn't prevent duplicate side effects, doesn't carry identity, and doesn't compare on conflict. `computeIfAbsent` and `compute` exist for exactly these cases.
