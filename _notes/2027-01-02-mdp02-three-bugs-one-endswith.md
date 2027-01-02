---
layout: post
title: "Three Bugs, One endsWith"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [web, media, url-parsing, bug-fix, spi-contract, connectors]
---

# Three Bugs, One endsWith

Code review of the MediaCapture implementation turned up three bugs — and all three had the same root cause: `endsWith()` on a raw URL.

Real-world media URLs carry query strings. A CDN-served video is `talk.mp4?token=abc123`, not `talk.mp4`. An HLS stream is `master.m3u8?session=xyz`. A fragment marker gives you `podcast.mp3#t=30`. None of these end with a file extension, so every `endsWith(".mp4")` check in the codebase was silently failing.

The damage was wider than it looked. Three separate methods all used the same pattern:

![URL extension matching before and after urlPath()](images/mediacapture-url-bugs.svg)

`mimeFromUrl()` returned `null` for any URL with a query string — so DIRECT media got no MIME type. `detectMediaType()` missed `.m3u8` and `.mpd` extensions — so HLS and DASH streams were misclassified as DIRECT. And `isDirectMediaUrl()` returned `false` for videos on CDNs — so embedded platform URLs (YouTube with a `.mp4` direct link) got classified as EMBED instead of DIRECT.

The fix was a single helper — `urlPath()` — that strips the query string and fragment before the extension check. Find the first `?` or `#`, truncate there, lowercase the result. All three methods now call it instead of working on the raw URL.

## The Contract That Lied

The second bug was a different species: `RefWebPlatform` declared `supports(MediaCapture.class) == true` in its capability set, but `downloadMedia()` threw `UnsupportedOperationException`. The supports/throws mismatch breaks the SPI contract — callers that check `supports()` before calling a capability method expect it to work.

The `NoOpMediaCaptureRef` singleton was the problem. Discovery returned empty (fine for a ref implementation), but download was a dead end. We replaced it with a proper `RefMediaCapture` class that delegates to the existing `Fetch` sub-interface — register a URL in the in-memory backend, and `downloadMedia` fetches it as bytes and writes to a temp file. Same pattern the other ref sub-interfaces already follow.

## Duplicates from the Same Element

The third bug: a `<video>` with both a `src` attribute and a nested `<source>` pointing to the same URL produces two `MediaReference` entries. The discovery loop processes `video[src]` first, then `video > source[src]` second — and never checks whether the URL has already been collected.

A URL-level dedup in `addReference` fixed it. Linear scan over a list that is never more than a handful of items. The first occurrence wins, so the richer metadata from the parent element (VIDEO source type, inferred MIME) takes precedence over the nested SOURCE element.

Three bugs, three fixes, one code review. The kind of session where each fix takes ten minutes but the code review that found them was worth its weight.
