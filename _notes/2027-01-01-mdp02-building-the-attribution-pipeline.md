---
layout: post
title: "Building the Attribution Pipeline"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [voice, stt, diarization, attribution, panama-ffi, connectors]
series: issue-490-timestamped-transcription
---

# Building the Attribution Pipeline

Continues from [Voice Identity: From a Failed Transcription to Enterprise Speaker Recognition](2027-01-01-mdp01-voice-identity-from-a-failed-transcription.md).

The previous entry identified what was missing. This one builds the first two layers: timestamped transcription and speaker attribution.

## Timestamps from two native APIs

CaseHub has two whisper-based STT paths. Both use Panama FFI to call native C libraries, but through different APIs — whisper.cpp directly, and sherpa-onnx's offline recognizer which wraps whisper internally. The goal: both produce the same `TranscriptionResult` with a `List<TranscriptionSegment>`, where each segment carries `startMs`, `endMs`, `text`, and `confidence`. Callers shouldn't know or care which native library produced the data.

The whisper.cpp path was straightforward. After inference, `whisper_full_n_segments` tells you how many segments exist, then you walk them with `whisper_full_get_segment_t0`, `t1`, and `text`. The timestamps come back as centiseconds — multiply by ten. The critical detail is thread safety: inference and segment extraction must happen atomically under the same lock. If another thread runs inference between your decode and your segment read, you get someone else's segments.

```java
private TranscriptionResult runInferenceWithSegments(...) {
    inferenceLock.lock();
    try (Arena arena = Arena.ofConfined()) {
        // ... run inference ...
        List<TranscriptionSegment> segments = extractSegmentsUnlocked();
        return new TranscriptionResult(text, language, 1.0, segments);
    } finally {
        inferenceLock.unlock();
    }
}
```

The sherpa-onnx path required understanding the native struct layout. `SherpaOnnxOfflineRecognizerResult` is a C struct with seventeen fields. The segment data lives at the tail: `segment_timestamps` at byte offset 88, `segment_durations` at 96, `segment_texts_arr` at 112, `segment_count` at 120. Getting these offsets wrong means reading garbage from native memory — there's no type checker protecting you across the FFI boundary. I verified the layout against the v1.13.6 `c-api.h` header.

The config side also needed a change: setting `enable_segment_timestamps = 1` in the whisper model config at offset 88 (different struct, same offset — a coincidence). We always enable it regardless of whether the caller asked for timestamps. The overhead is negligible — whisper segments internally anyway, this just exposes the data. The caller controls whether to read the segments through `TranscriptionOptions.timestamps()`.

![Attribution pipeline data flow](images/attribution-pipeline-flow.svg)

## The merge algorithm

With timestamps in place, the merge is pure geometry. A `TranscriptionSegment` knows when a phrase was spoken (0–2000ms). A `DiarizedSegment` knows who was speaking during a time range (Alice: 0–2500ms, Bob: 2500–6000ms). The merge assigns each transcription segment to whichever diarized segment has the most temporal overlap.

![How timestamp overlap merge works](images/timestamp-overlap-merge.svg)

The interesting part is consolidation. Three consecutive transcription segments attributed to Alice shouldn't produce three separate lines — they should merge into a single `AttributedLine` with the combined text and the spanning time range. But when Alice stops and Bob speaks and Alice resumes (A→B→A), that's three distinct lines. The algorithm tracks a running speaker and flushes when it changes.

When no diarized segment overlaps a transcription segment at all — the speaker falls back to "unknown". When diarization isn't configured, every line is "unknown". This makes the output contract consistent regardless of whether diarization ran.

## The design I nearly got wrong

I initially framed multi-speaker attribution as a special case. The "simple" path was the default, and attributed transcription was an extra feature for the callers who needed it.

That's backwards. Any conversation with more than one person — meetings, customer calls, legal proceedings, clinical consultations — needs to know who said what. Entity-recognised transcription isn't a feature on top of STT. It's the expectation. Single-speaker transcription is the simpler special case within that, not the other way around.

This shifted the API design. Instead of composable primitives that callers wire together themselves, we built a two-tier interface:

![Two-tier voice API surface](images/two-tier-voice-api.svg)

The simple path stays dead simple — `SpeechToText.transcribe()` returns a `TranscriptionResult`. For anything beyond single-speaker, `VoiceTranscriptionConfig` controls what runs. It's a builder-style record where `withDiarization(3)` forces timestamps on automatically (the merge needs them), wires up the diarization service, and routes everything through `VoiceTranscriptionService`. The config maps cleanly to YAML:

```yaml
language: en
timestamps: true
diarization:
  numSpeakersHint: 3
  clusterThreshold: 0.5
```

The composable primitives still exist — `TranscriptAttribution`, `TimestampOverlapAttribution`, `SpeechToText`, `SpeakerDiarizationService` are all independent SPIs. The config-driven service composes them. Nothing prevents a caller from wiring the pieces differently. But the common path — give me attributed text from this audio — is one call with a config object.

## Whisper as the default

A tangent that clarified a design assumption: the sherpa-onnx streaming path uses zipformer, a transducer architecture designed for low-latency streaming. In practice, its transcription quality is poor compared to whisper. That's not a tuning issue — it's structural. Whisper's encoder-decoder attention spans the full audio context before making any decision. Zipformer processes incrementally, each token seeing only what came before it. Add that whisper was trained on 680,000 hours of diverse web audio while the available zipformer models use far smaller datasets, and the quality gap is predictable.

This is exactly why `WhisperSpeechToText` exists as a direct whisper.cpp binding for streaming — it buffers chunks and re-runs inference on the accumulated audio for partial results. Not true token-level streaming, but the quality difference makes it the right tradeoff. Zipformer stays available for resource-constrained environments and SPI validation, but whisper is the default everywhere that quality matters.

## What this opens up

The attribution pipeline is the foundation for everything in the voice identity epic. Diarization tells you *someone different* is speaking. The next step — speaker identification from a voice bank — tells you *who*. That's where the 30k-voice ANN index and the two-tier conversation cache come in. But those need attributed segments to work with, and now they have them.
