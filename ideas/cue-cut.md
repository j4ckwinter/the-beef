---
status: found
found: 2026-12-21
title: cue cut
pitch: A local-first browser studio for product demos that uses Chrome 159's new timestamped Web Speech API and Gradium's tiny 22 MB browser TTS to auto-speed-ramp silent screen recordings so every click lands dead-on with your narration, exporting crisp MP4 or GIF via WebCodecs.
demo: Drop a 40-second silent screen recording of a web app into cue cut, click three key moments on the timeline to drop beat markers, speak a rough scratch voiceover (or paste a script to voice with Phonon on-device), watch the video segments smoothly speed-ramp to hit every spoken cue on the exact word, and export a 60fps MP4 and GitHub-ready GIF in seconds with zero uploads.
sources:
  - https://x.com/dannymoerkerke/status/2133233527286083836  # posted 2026-12-16
  - https://huggingface.co/blog/phonon-small  # posted 2026-12-15
  - https://x.com/EricBezzam/status/2134008464926200060  # posted 2026-12-18
---

Two platform releases landed this week that fit together like lock and key: Chrome 159 added timestamps to the built-in Web Speech Recognition API, and Gradium open-sourced Phonon Small, a 12–22 MB text-to-speech model with word-level timings that runs right in the browser. Recording a tight 30–60 second product demo is notoriously painful — you either fumble clicks while talking or spend an hour manually slicing silent footage in a video editor. Pairing word-level speech timings with automatic video speed-ramping solves that in one browser tab.

## Rough scope

1. **Silent capture or drop-in timeline.** Record a browser tab/screen via `getDisplayMedia` or drop an existing MP4/WebM screen recording, with automatic click/scene-change detection to suggest initial beat markers on the timeline.
2. **Timestamped narration track.** Record a casual scratch voiceover transcribed locally with Chrome 159's timestamped Web Speech API (automatically trimming dead pauses and stumbles), or type/edit a tight script synthesized in-browser with Gradium's 22 MB Phonon TTS model and its exact word timings.
3. **Beat-to-word auto speed-ramping.** Pin any script phrase to a visual beat marker on the video; the engine smoothly speed-ramps (0.75x–2.5x) or holds subtle micro-freezes between beats so every button click, modal and result lands on the exact spoken word.
4. **Synced captions and polish.** Render crisp word-highlighted captions from the exact speech timestamps, optional subtle background padding/rounded frame, and instant live preview.
5. **Local WebCodecs MP4 and GIF export.** Mux the retimed 60fps video, narration track and captions into a downloadable MP4 or lightweight README-ready GIF completely client-side via WebCodecs.

## Fit

Directly scratches an itch every indie builder (and Jack's own `the-beef` showcase workflow) hits weekly, while showcasing cutting-edge browser APIs — Chrome 159 Web Speech timestamps, WebCodecs, Web Audio and tiny on-device TTS — in a polished React timeline UI.

## How it runs free

Static Vite/React app hosted on Vercel's free tier. Transcription uses Chrome 159's built-in Web Speech API with timestamps; optional voice synthesis runs Gradium Phonon Small (12–22 MB) locally in the browser; video retiming and MP4/GIF export run locally with WebCodecs and WASM. Zero cloud rendering, zero paid TTS keys, zero uploads.

## Already-built check

Searched the web, GitHub and npm. Screen Studio is a paid macOS-only recorder focused on cursor zoom rather than narration-driven video speed-ramping; Loom and Descript are paid cloud SaaS tools; GitHub repos like `Rhythm-Sanghi/Framely`, `apoorvdixit88/autonarrate`, `Arnavxy/product-video-kit` (2 stars) and `p8ul/tutorial-narrator` (0 stars) are small niche projects. Nothing widely adopted auto-times a screen recording to word-level speech cues completely locally in the browser. npm name `cue-cut` is free.
