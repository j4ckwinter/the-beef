---
status: found
found: 2026-12-25
title: tape scout
pitch: A local-first video event finder and highlight studio powered by SenseNova-Decision-4B that scans hours of raw match, dashcam or usability-test footage against plain-English visual rules, draws spatial bounding boxes on every hit, and exports a highlight reel.
demo: Drop a 45-minute match or usability recording into tape scout, type two plain-English rules like "every shot on target" and "every time the user hesitates on checkout", watch the timeline populate live with colour-coded hits and on-frame bounding boxes at ~8 decisions per second on an RTX 3070, filter the hits, and export a stitched highlight clip in the browser.
sources:
  - https://github.com/OpenSenseNova/SenseNova-Decision  # posted 2026-12-23
  - https://x.com/SenseTime_AI/status/2135710395101073913  # posted 2026-12-23
---

SenseTime just open-sourced SenseNova-Decision-4B under Apache 2.0—a multimodal 4B decision model built specifically for fast structured calls (~125ms per vision decision on an 8 GB consumer GPU), natural-language object localization and video temporal grounding. Scrubbing through hours of raw Sunday-league footage, dashcam clips, GoPro rides or unedited user-testing sessions to find the handful of moments that matter is still painfully manual, and cloud video-indexing tools charge by the minute.

## Rough scope

1. **Multi-rule visual detector.** Drop in a long local MP4/WebM/MOV file and define plain-English visual rules (with optional confidence thresholds and padding seconds before/after each hit), queued to a local SenseNova-Decision-4B server in 8-bit/Q4 GGUF.
2. **Live grounded timeline and heat strip.** Stream detections into an interactive multi-track timeline as frames are scanned, showing confidence spikes, colour-coded rule markers and instant thumbnail previews on hover.
3. **On-frame spatial bounding-box playback.** Play back any hit with SenseNova-Decision-4B's spatial bounding boxes and labels overlaid smoothly on a synced HTML5/Canvas player so you can verify why each moment matched.
4. **Hit triage and chapter notes.** Keyboard-driven keep/reject triage (`J/K/Space/X`) to trim false positives, adjust in/out handles and group moments into named chapters.
5. **In-browser highlight reel and EDL export.** Stitch kept clips into a single MP4 highlight reel directly in the browser via WebCodecs/FFmpeg.wasm, or export chapter markers (CSV, YouTube timestamps, DaVinci/Premiere EDL).

## Fit

Plays directly to Jack's strengths in responsive React/TypeScript media UIs, browser performance (Canvas/WebCodecs) and local AI on his RTX 3070, with obvious appeal across sports, dev usability testing and creator workflows.

## How it runs free

Browser studio hosted free on Vercel (or run locally), backed by a free local `llama.cpp`/vLLM server running Apache-2.0 `SenseNova-Decision-4B` (8-bit or Q4 GGUF fits comfortably in 8 GB VRAM on Jack's RTX 3070). Clip stitching runs locally in the browser via WebCodecs/FFmpeg.wasm. Zero cloud video uploads or paid APIs.

## Already-built check

Searched the web, GitHub and npm. TwelveLabs and OpusClip are paid cloud-API platforms; Descript and Premiere search primarily by speech transcript rather than custom visual-spatial event rules; `OpenSenseNova/SenseNova-Decision` ships raw weights and request docs without an interactive timeline or highlight-reel studio. npm name `tape-scout` is free.
