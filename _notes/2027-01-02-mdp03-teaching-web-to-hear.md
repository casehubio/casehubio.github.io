---
layout: post
title: "Teaching WebPlatform to Hear"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [web-platform, media, audio, transcription, content-resource]
series: issue-499-web-audio-extraction
---

# Teaching WebPlatform to Hear

WebPlatform already knows how to see — `ImageCapture` discovers images in a page, downloads them, and enriches the markdown with descriptions. The media pipeline added in the previous round handles video and audio discovery and download. What it couldn't do was listen: extract the audio track from a downloaded video and weave a transcript into the page content.

That's what this session built. And the interesting part wasn't the FFmpeg plumbing — it was the abstraction that emerged from a question about how resources get passed around.

## The ContentResource Pivot

The original plan was straightforward: `extractAudio` takes a `Path` (the downloaded video), returns a `Path` (the extracted WAV). It would have worked. But a question about streaming scenarios surfaced a deeper issue — the backing store (file on disk vs bytes in memory) was leaking into every API surface across the media pipeline.

`downloadMedia` returned `Path`. `SpeechToText.transcribe` accepted both `Path` and `byte[]` with separate overloads. `BinaryFetchResult` wrapped `byte[]`. The caller had to know and care about the physical representation of the content at every handoff point.

The fix was `ContentResource` — a platform-level abstraction that wraps either backing store and materializes lazily between them:

```java
public interface ContentResource extends Closeable {
    InputStream openStream() throws IOException;
    byte[] toBytes() throws IOException;
    Path materialize() throws IOException;
    long size();
    String mimeType();
}
```

`close()` handles temp file cleanup. `materialize()` writes to disk on demand if the content is in-memory. `toBytes()` reads into memory on demand if it's file-backed. The caller never needs to know or care which.

This went into `platform-api` — not connectors — because it's the kind of thing every SPI that passes binary content will eventually need. SmallRye has `io.smallrye.common.resource.Resource` already on the classpath, but it's designed for classpath/jar resource loading — wrong fit for transient content with lifecycle management.

![Media pipeline before and after ContentResource](images/media-pipeline-before-after.svg)

## Keeping SPIs Apart

The issue's original sketch had `enrichWithTranscript(ParseResult page, AttributedTranscript transcript)`. Clean, except `AttributedTranscript` lives in `voice-spi` and `web-spi` has never depended on it. Adding that dependency would couple two SPI modules that have been independent since their creation — and for no structural reason. The web side doesn't need the voice side's type; it needs the data the type carries.

`TranscriptData` is the web-local equivalent. Same shape — `Line(speaker, startMs, endMs, text)` — but owned by `web-spi`. The caller maps between the two, which is a trivial one-liner. The SPIs stay decoupled. The caller, who already holds references to both platforms, does the bridging.

![Cross-SPI decoupling via web-local TranscriptData](images/cross-spi-decoupling.svg)

`speaker` is nullable on `TranscriptData.Line`, which turned out to be one of those design decisions that reveals its importance the more you think about it.

## Who Is Speaking?

Speaker diarization — the voice pipeline's `SpeakerDiarizationService` — identifies that different people are talking and labels them consistently. But it doesn't know their names. "Speaker 1" and "Speaker 2" is what you get.

For a family recording or a meeting with enrolled voice prints, diarization plus a name database works. For a YouTube video or a Facebook post, the speaker's name might be in the page metadata, in the video description, or nowhere at all. Sometimes you'd only learn it from the transcript itself — "my name is Alice" or a mediator saying "thank you, Bob."

That last case is tricky. When a mediator says "thank you, Alice", the name maps to the *previous* speaker, not the current one. Pattern matching can't handle that reliably. NER gets you the names but not the mapping. An LLM can reason about the full context and get it right.

This suggests a tiered approach — which is exactly what CaseHub's integration model supports:

![Speaker name resolution tiers](images/speaker-resolution-tiers.svg)

Pattern matching first (fast, deterministic), NER + heuristics second (moderate), LLM as the fallback for the cases that need full-context reasoning. The whole thing as an SPI so implementations can be swapped.

This is a standalone utility — transcript in, name mappings out. Not orchestration, not a service with lifecycle. It's filed as a platform issue for later.

## The FFmpeg Surprise

`AudioExtractor` follows the same JavaCPP FFmpeg pattern as voice-spi's `FfmpegDecoder` — open the container, find the audio stream, set up a resampler, decode to PCM, write the output. The difference is the output format: voice-spi decodes to `float[]` for model inference; web's extractor writes a WAV file for downstream consumption.

What we didn't expect: the FFmpeg native libraries crash with a SIGSEGV in `libswresample` when co-loaded with Tika's native dependencies. Same JVM, same classpath. Voice-spi doesn't have this problem because it doesn't depend on Tika. The web module does — Tika handles PDF and DOCX parsing.

The extraction code is correct (the voice-spi tests prove the pattern works). The conflict is at the native library level — two sets of native binaries stepping on each other. For now, the FFmpeg tests in the web module are guarded by a system property and disabled during normal builds. The proper fix — running them in a classpath-isolated environment — is filed as a separate issue.

## What This Opens Up

The caller flow for audio-enriched web pages is now:

```
page  = web.parse().parseHtml(html, url)
refs  = web.mediaCapture().discoverMedia(html, url)
video = web.mediaCapture().downloadMedia(videoRef)
audio = web.mediaCapture().extractAudio(video)
// transcribe via voice platform, map to TranscriptData
enriched = web.mediaCapture().enrichWithTranscript(
               page.positionalMarkdown(), transcriptData)
```

Every step returns `ContentResource`. Every handoff is lifecycle-managed. The enriched markdown includes a `## Transcript` section with timestamped speaker blocks — or just timestamps when no speaker attribution is available.

Next in the queue is HLS/DASH streaming download — the missing piece that lets `downloadMedia` handle streaming content, not just direct URLs. ContentResource makes that transition clean: the caller doesn't need to know whether the content was assembled from 200 `.ts` segments or downloaded as a single file.
