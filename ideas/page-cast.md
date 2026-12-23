---
status: found
found: 2026-12-23
title: page cast
pitch: A local-first browser studio powered by NeuTTS Mini-1 that turns any EPUB, PDF or long-read article into a multi-voice narrated audiobook with instant 5-second on-device voice cloning, word-synced reading and offline M4B/MP3 export.
demo: Drop an EPUB chapter into page cast, record a 5-second sample of your own voice (or assign distinct voices to narrator and dialogue characters), hit play to hear sub-50ms on-device narration with live word highlighting, click any sentence to jump straight to that moment, and export a chaptered offline audiobook file with zero uploads.
sources:
  - https://x.com/neuphonicspeech/status/2135387233343385998  # posted 2026-12-22
---

Neuphonic just open-sourced NeuTTS Mini-1: a tiny 47M-parameter text-to-speech model across 9 languages that fits in 200 MB of memory, hits sub-50ms time-to-first-audio-byte, and clones a voice completely offline on-device. People already pay steep monthly subscriptions for Speechify or ElevenReader just to listen to articles, newsletters and ebooks, and still cannot clone a parent's voice for kids' bedtime stories without uploading private audio to the cloud. Putting NeuTTS Mini-1 into a polished local-first reading and audiobook studio makes private, multi-voice listening instant and free.

## Rough scope

1. **Universal document ingester.** Parse EPUBs, PDFs, Markdown files or pasted article URLs entirely client-side into clean chapters and paragraphs, stripping nav chrome and footnotes.
2. **Instant on-device voice lab.** Record or drop a 5-second voice clip in the browser to create reusable local voice profiles stored in IndexedDB, powered by NeuTTS Mini-1 running on-device with WebGPU/WASM (or optional local server bridge on Jack's PC).
3. **Automatic dialogue casting.** Detect quoted dialogue vs. narration per chapter so users can assign distinct voices to the narrator and key characters, with inline overrides for any paragraph.
4. **Word-synced reader and instant scrubbing.** Stream audio chapter by chapter with live word-level highlighting, variable speed without pitch warp, click-any-word playback jumping and sleep timer.
5. **Offline audiobook packager.** Render and mux finished chapters client-side into downloadable MP3 or chapter-marked M4B files ready for any phone or podcast player.

## Fit

Combines real-time browser audio engineering, clean React reading UI craft and a brand-new Dec 2026 open-weights voice model into a product real readers and parents would immediately share and use.

## How it runs free

Static Vite/React PWA hosted on Vercel's free tier. Document parsing, voice cloning, NeuTTS Mini-1 inference and MP3/M4B muxing run locally in the browser (WebGPU/WASM) with an optional local runner mode for Jack's RTX 3070 PC. Zero cloud TTS costs, zero subscriptions, zero audio uploaded.

## Already-built check

Searched the web, GitHub and npm. Speechify and ElevenReader are paid cloud SaaS apps; open-source repos like `cyanxxy/offline-voice-studio`, `rahilmehta-dev/ScrollTone` (Docker + Kokoro + Ollama) and `SysAdminDoc/BetterTTS` are niche local utilities. Nothing widely adopted offers a zero-install browser audiobook studio built on NeuTTS Mini-1's 47M instant voice cloning with multi-voice dialogue casting and chaptered export. npm name `page-cast` is free.
