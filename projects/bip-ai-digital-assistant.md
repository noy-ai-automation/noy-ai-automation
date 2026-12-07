# 🦖 Bip AI digital assistant: a voice assistant on a pocket device

[← Back to profile](../README.md)

**A personal assistant that speaks Hebrew, has a face and a mood, and fits in your pocket.**

Bip runs on an M5Stack StickS3, a matchbox-sized ESP32-S3 device with a tiny screen, microphone, speaker and motion sensor. You hold a button, ask a question, and an animated character answers out loud. The stick is only the body. The brain runs on a home server on the same network.

## What it does

- **Talks in Hebrew.** Speech-to-text runs locally and is tuned for Hebrew, so voice data stays at home.
- **Starts answering fast.** Replies are streamed sentence by sentence, so the first words play while the rest is still being generated.
- **Two personalities.** A kid profile (playful character, child-safe rules, daily usage limits, a restricted set of tools) and a parent profile unlocked by a button code that is never stored on the device.
- **Uses real tools.** Calculator, clock, weather for any day and place, currency rates, web search, memory, reminders, timers and alarms, shopping list, calendar and email, and smart-home control with a configurable block-list (the door lock is always off-limits).
- **Has a life of its own.** Mood and energy, reactions to shaking, tilting and flipping, a weather and clock page, and a sleep mode.
- **Easy setup.** Flash from the browser, set up Wi-Fi from a web page, and the stick finds the server on the network by itself.
- **Parent visibility.** A local-only conversation log page.

## High-level architecture

```mermaid
flowchart LR
    S["StickS3<br/>face · mic · speaker · IMU"] -- "Wi-Fi" --> SV["Home server<br/>Python / FastAPI"]
    SV --> STT["Local speech-to-text<br/>(Hebrew)"]
    SV --> AG["Claude agent<br/>+ tools · per-profile rules"]
    SV --> TTS["Text-to-speech<br/>sentence by sentence"]
    TTS -- "audio + emotion" --> S
```

## Engineering highlights

- **Cost-aware design.** Free local speech stack and the owner's existing AI subscription, with no pay-per-call voice APIs. A mock mode runs the whole system with zero API calls for testing.
- **Latency work.** Measured end-of-question to first sound and cut it down by streaming and by moving speech synthesis into worker processes.
- **Safety for a child user.** Tool permissions per profile, daily limits, a parent code that never touches the device, and a hard block-list for sensitive smart-home devices.
- **A text simulator** to test conversations from the desktop without hardware.

## Status

Working daily on real hardware. Calendar, email and smart-home integrations are connected. Next up: messaging integrations and a morning briefing.

**Stack:** ESP32-S3 (M5Unified, PlatformIO) · Python · FastAPI · Claude via Agent SDK · Whisper · mDNS · browser-based flashing
