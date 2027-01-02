---
layout: post
title: "Teaching WebPlatform to See Media"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [web, media, spi, binary-fetch, html-parsing, connectors]
---

# Teaching WebPlatform to See Media

The voice transcription pipeline is proven — real native STT, real diarization, real attribution merge, all wired through `VoiceTranscriptionService` and verified with actual Sherpa-ONNX models. That was the starting point: an integration test exercising the full attributed transcription stack end-to-end, gated by `@EnabledIf` so it only runs when the native libraries and models are present.

With transcription working, the question becomes: how does an agent get the audio in the first place? When the source is a web page with an embedded video, the answer is a pipeline that starts with fetch, discovers the media, downloads it, extracts the audio track, transcribes it, and enriches the page with the result. CaseHub's connectors didn't have the first three steps.

## A Protocol Violation Hiding in Plain Sight

The first step was binary fetch — `WebPlatform.Fetch` only returned `String html`, hardcoded to `BodyHandlers.ofString()`. We added `BinaryFetchResult` and `fetchBinary()` to the SPI. The interesting find was in `DefaultFetch`: it was creating a new `java.net.http.HttpClient` per request. Every single fetch spun up a fresh connection pool, a fresh thread pool, none of them ever closed. The connectors project has a `shared-http-client` protocol — `HttpHelper.CLIENT` is the singleton — and this had been quietly violating it since the class was written.

The fix was straightforward: create one `HttpClient` at construction time and handle cookies via manual `Cookie` header injection rather than per-request `CookieManager` instances. Session cookies and per-request cookies get merged into a single header. The same shared client serves both text and binary fetch.

## MediaCapture: Following the ImageCapture Pattern

The design question for media discovery was whether to add two new capability sub-interfaces (`MediaDiscovery` + `MediaDownload`) or one combined `MediaCapture`. I went with one, following the precedent `ImageCapture` sets.

![WebPlatform capability sub-interface pattern](images/webplatform-capability-pattern.svg)

`ImageCapture` groups "find images in HTML" with "enrich markdown with descriptions" — the two operations consumers use together. `MediaCapture` does the same: `discoverMedia()` scans HTML for `<video>`, `<audio>`, `<source>`, iframe embeds (YouTube, Vimeo, Facebook, and others), and OpenGraph meta tags. `downloadMedia()` fetches the binary to a temp file, using the same binary fetch infrastructure underneath.

The `MediaReference` record carries a `MediaType` enum — `DIRECT`, `HLS`, `DASH`, `EMBED`. This session only handles `DIRECT` downloads. HLS and DASH are recognised by discovery (the enum values exist, the m3u8/mpd detection works) but download throws `UnsupportedOperationException` until that work lands. Same for platform embeds. Recognising the type without handling it is deliberate — callers can filter by what's downloadable now and know what's coming.

## The Pipeline Takes Shape

![Media extraction pipeline](images/media-pipeline-flow.svg)

Three stages are wired and tested. The remaining two — audio extraction from video containers and transcription enrichment — connect through to the voice platform work that started this session. FFmpeg integration already exists in `voice-spi` for decode; the enrichment follows the same `enrichMarkdown` pattern that `ImageCapture` uses. When those land, an agent will be able to fetch a conference talk page, discover the embedded video, download it, extract the audio, transcribe it with speaker attribution, and get the transcript inserted into the page markdown — all through the connector SPI.

The review caught three things worth fixing in follow-up: URL extension matching breaks on query strings (the kind of URL every CDN serves), the ref platform claims to support `MediaCapture` but throws on download, and a video element with both a `src` attribute and nested `<source>` children produces duplicate references. All filed, all XS.
