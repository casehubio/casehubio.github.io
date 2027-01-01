---
layout: post
title: "Teaching SpeechToText to Hear MP3"
date: 2027-01-01
entry_type: note
subtype: diary
projects: [casehubio/connectors]
tags: [voice, audio, ffmpeg, spi]
---

# Teaching SpeechToText to Hear MP3

The voice platform's `SpeechToText` interface has had a WAV-only problem since day one. Both the sherpa-onnx and whisper.cpp inference paths need 16kHz mono PCM — `float[]` samples fed to a native recogniser. The existing `WavReader` handled the WAV-to-PCM conversion, and everything that called `transcribe()` was expected to deliver WAV. That's fine when you control the audio source, but WhatsApp voice messages arrive as OGG/Opus. Mobile recordings are M4A. Browser captures are often MP3. Every caller was either pre-converting somewhere upstream or failing with "Not a WAV file: missing RIFF header."

The fix is a format conversion layer at the SPI boundary — the point where raw audio bytes enter the voice subsystem.

![SpeechToText SPI before and after](images/stt-spi-before-after.svg)

## The SPI contract change

The old `SpeechToText` interface had `transcribe(byte[], TranscriptionOptions)` as its abstract method. Implementations received raw audio bytes and had to know what format they were in. The new contract flips this: the abstract method is `transcribe(float[], int, TranscriptionOptions)` — implementations receive decoded PCM samples and a sample rate. Format detection and decoding happen in default methods on the interface itself, so every caller gets transparent multi-format support without touching their code.

```java
public interface SpeechToText {
    TranscriptionResult transcribe(float[] samples, int sampleRate,
                                   TranscriptionOptions options);

    default TranscriptionResult transcribe(byte[] audio, TranscriptionOptions options) {
        AudioData decoded = AudioDecoder.decode(audio,
                options != null ? options.audioFormat() : null);
        return transcribe(decoded.samples(), decoded.sampleRate(), options);
    }
    // ...
}
```

Pre-release discipline makes this painless. Changing an SPI signature in a shipped API would be a breaking change requiring deprecation cycles. Here it's a single atomic commit that updates the interface, both implementations, and every test stub.

## Why JavaCPP FFmpeg, not pure Java

For WAV, the existing pure-Java parser stays — WAV "decoding" is just reading PCM samples out of a byte buffer. No external dependency needed for the common case.

For compressed formats, the options narrowed fast. Pure-Java decoders exist for MP3 (JLayer, LGPL) and OGG/Vorbis (vorbis-java, Apache 2.0). But M4A/AAC has no clean pure-Java option — JAAD is GPL, which is off the table. Rather than assembling three separate decoder libraries and still having a gap, JavaCPP FFmpeg presets cover everything in one dependency. The native libraries are bundled in classifier JARs per platform — Linux, macOS, Windows, both x86_64 and arm64. No system install, no PATH configuration, fully distributable.

The JNI overhead is negligible for compressed formats where the actual decoding dominates. For WAV it would be pure overhead — hence keeping the pure-Java path.

## Magic bytes over caller hints

Format detection uses magic bytes from the file header rather than relying on callers to set `TranscriptionOptions.audioFormat()`. RIFF+WAVE for WAV, ID3 or 0xFF sync for MP3, OggS for OGG, ftyp at offset 4 for M4A. The caller hint serves as a fallback when detection returns unknown, but in practice magic bytes are more reliable — callers get format wrong more often than file headers do.

![AudioDecoder format detection flow](images/audio-decoder-flow.svg)

## The decode-once pattern

`VoiceTranscriptionService` orchestrates both speech-to-text and speaker diarisation on the same audio. Previously it passed the file path to both services. Now it decodes once via `AudioDecoder` and passes the decoded `AudioData` to both consumers. The diarisation SPI gains a new default method accepting `AudioData` that writes a temporary WAV for backward compatibility — existing diarisation implementations that work with files continue to work without changes, but can migrate to direct `float[]` input later.

The conversion is invisible to callers. `ConnectorVoiceApi.transcribe()` and `SttTranscribePlugin` both call `SpeechToText.transcribe(byte[], opts)`, which is now a default method that decodes before delegating. Neither needed a code change.

There's a clean separation now: `AudioDecoder` handles format concerns, `AudioResampler` handles sample rate, and implementations handle inference. Each does one thing.
