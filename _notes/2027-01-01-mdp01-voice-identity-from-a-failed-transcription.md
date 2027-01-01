---
layout: post
title: "Voice Identity: From a Failed Transcription to Enterprise Speaker Recognition"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [voice, stt, diarization, speaker-identification, playbooks, connectors]
---

# Voice Identity: From a Failed Transcription to Enterprise Speaker Recognition

I wanted to transcribe a video. A GDC Vault talk on AI navigation — three speakers, an hour long, free to watch. The kind of thing you'd expect a platform with STT, speaker diarization, and speaker identification to handle in its sleep.

It couldn't.

Not because the capabilities don't exist — they do. CaseHub connectors has batch and streaming STT (whisper.cpp and sherpa-onnx), CAM++ speaker embedding extraction, cosine-distance speaker identification with file-backed voiceprint persistence, and full pyannote-based diarization. All implemented in Java with Panama FFI to native C libraries. All tested. All wired into CDI.

The problem was that none of them could be *composed* into the workflow I actually needed. And when I tried to work around the gaps, I reached for ffmpeg and whisper-cli instead of fixing the connectors — which is exactly the wrong instinct.

## The connector is the abstraction

![Playbook composition — connectors vs raw tools](images/playbook-composition.svg)

The exercise exposed a principle I should have applied from the start: if a connector can't do something, that's a connector gap, not a reason to bypass it. The playbook should compose connector Java API calls. If a step can't be expressed as a connector call, that's the signal to extend the connector.

What I actually needed was a chain: fetch the page, discover the embedded HLS video, download the audio stream, transcribe it with timestamps, diarize it to identify speakers, merge the two into attributed text, and enrich the page result with the transcript. Like `ImageCapture.enrichMarkdown` already does for images on a page — but for video.

## Where the chain breaks

![Connector gap chain](images/connector-gap-chain.svg)

Auditing the web and voice connectors against this workflow surfaced gaps at every stage:

**WebPlatform** returns `FetchResult(String html, ...)` — literally hardcoded to `BodyHandlers.ofString()`. It can't fetch binary content at all, let alone discover embedded media, resolve HLS playlists, or reassemble TS segments. There's no `web-pipeline-steps` module. The page loaded fine; the video inside it was invisible to the connector.

**VoicePlatform** has `SpeechToText.transcribe()` but `TranscriptionResult` was `(text, language, confidence)` — no timing information. For diarization merge, you need to know *when* each segment was spoken. The timestamps were available inside whisper.cpp (the `WhisperLibrary` already binds `whisperFullGetSegmentT0` and `T1`), but `shimTranscribe` concatenated everything into a single string and threw the timing away.

**Diarization** exists as `SpeakerDiarizationService` with real sherpa-onnx implementation, but it's a separate path with no pipeline step and no merge operation to combine it with STT output.

## Fixing the timestamp gap

![TranscriptionResult before and after](images/transcription-result-before-after.svg)

I started with the voice SPI. `TranscriptionResult` gained a `List<TranscriptionSegment>` where each segment carries `startMs`, `endMs`, `text`, and `confidence`. `TranscriptionOptions` gained a `timestamps` boolean. Both are backward compatible — the existing 3-arg constructor defaults to an empty segment list, and timestamps defaults to false.

The whisper.cpp implementation was the interesting part. After `shimTranscribe` runs `whisper_full` on the context, the segment data is still sitting there — accessible via `whisperFullNSegments`, `whisperFullGetSegmentT0`, `T1`, and `Text`. The original code freed the concatenated result string and walked away. Now, when timestamps are requested, `runInferenceWithSegments` holds the inference lock across both the whisper call and the segment extraction, reads each segment's centisecond timestamps, converts to milliseconds, and populates the result.

The thread safety is the detail that matters. The initial implementation ran inference, released the lock, then extracted segments in a separate lock acquisition. Claude caught the race during review — between those two calls, another thread could call `shimTranscribe` on the same context and overwrite the segment data. The fix was straightforward: hold the lock across both operations atomically.

## The bigger picture: voice identity at enterprise scale

The transcription work was the starting point, but the conversation that followed was more interesting. What does attributed STT actually enable?

Consider a multiparty voice call. The LLM is a participant. Someone says "Hi" — the system knows it's me from my voiceprint in the speaker registry. My son walks in and says "Hi" — the system recognises a different voice, checks the registry, and responds: "Hello Leo, didn't expect you too."

That's not hypothetical. The `SpeakerRegistry` SPI exists. `CosineDistanceSpeakerRegistry` does cosine similarity matching against stored voiceprints. `CampplusSpeakerEmbeddingExtractor` produces 192-dimensional embeddings from audio. `FileVoiceprintStore` persists them. The missing piece is the real-time merge — feeding diarized segments through the registry during a live conversation to produce attributed text.

Scale that up. A company with 30,000 employees. Any of them could join any call. The system identifies participants without anyone telling it who's on the line.

![Two-tier voice identification](images/two-tier-voice-id.svg)

At 30k voiceprints, brute-force cosine scan takes ~1.5ms — usable for batch but starting to matter for real-time streaming where you're identifying speakers multiple times per second. The architecture that emerged: a two-tier system with a conversation-local cache backed by an enterprise ANN index.

The conversation cache holds voiceprints of speakers already identified in the current call — maybe four people. Every diarized segment checks there first. Microseconds, no network. On a cache miss, an async call to the index service runs HNSW approximate nearest-neighbor search against the full 30k. Match found — pull the voiceprint into the conversation cache. All subsequent utterances from that speaker resolve locally.

A typical four-person call makes four service calls total, then runs entirely from cache. The 30k scale problem disappears.

The step that makes this feel like a product rather than a capability: predictive cache warming. When you know who's likely to be on a call — from a calendar invite, a contact lookup, channel membership — pre-populate the conversation cache before the first word is spoken. The CalendarPlatform connector gives you attendees. MobilePlatform gives you contact resolution from phone numbers. ChatPlatform gives you channel members. Pre-warming a few extra voiceprints costs nothing — 768 bytes each. Better to over-predict than miss.

## What's next

Seven issues filed. The timestamped transcription SPI is done and the whisper.cpp implementation is working. The SherpaOnnx batch path still needs the same treatment. After that, the diarization merge (#491) is the highest-value step — it's what enables both the video transcription playbook and the real-time multiparty conversation use case.

The web media extraction (#489) is the larger undertaking — binary fetch, HLS/DASH stream handling, Playwright-assisted login for auth-gated platforms, and eventually OAuth2 connectors for YouTube, Facebook, and Instagram. But the voice identity service (#494) is the one that feels like it could become its own CaseHub product. A company-wide voice bank that any application on the platform can query. That's worth building properly.
