---
status: found
found: 2026-12-23
title: mug rig
pitch: A browser 3D face-puppeteering and reaction studio powered by Google's newly open-sourced GNM Prediction (GMR v4), turning a single portrait photo into a live webcam-driven 3D head with 383 expression controls, stylized shaders and transparent sticker export.
demo: Drop a single front-facing portrait photo into mug rig, watch it reconstruct an animatable 3D head mesh on-device, make faces into your webcam to drive eyebrows, squints and tongue live at 60fps, flip between realistic, clay, cel-shaded and retro PS1 shaders, and export a transparent WebM or GIF reaction sticker in one click.
sources:
  - https://x.com/chrisoffner3d/status/2133642994612072650  # posted 2026-12-17
  - https://x.com/NO8D_2026/status/2133561651269943535  # posted 2026-12-17
  - https://google.github.io/GNM/prediction/  # posted 2026-12-21
---

Google just open-sourced GNM Prediction (including the Apache 2.0 GMR v4 and GLR v4 TFLite models), which reconstruct a full parametric 3D head mesh, camera pose, joint rotations and 383 expression dimensions—right down to the tongue—from a single face photo or webcam feed locally. Until now, getting an expressive 3D avatar meant rigging models in Blender, paying for Live2D art, or installing heavy desktop VTuber suites. Wrapping GMR v4 in a playful browser studio turns any photo into a live 3D puppet anyone can drive and share in seconds.

## Rough scope

1. **Single-photo 3D head reconstruction.** Drop any portrait photo (or snap from webcam) to extract identity parameters and texture onto Google's GNM 3D head mesh using GMR v4 locally.
2. **Real-time webcam expression driving.** Track 729 facial landmarks and 383 expression weights live from the user's webcam with smoothing, expression amplification sliders and a neck-lock toggle.
3. **Stylized WebGL/WebGPU look-dev stage.** Render the live 3D head in React Three Fiber with one-click look presets—photorealistic lit bust, matte clay, comic cel-shaded, retro PS1 low-res dither and neon wireframe—plus draggable key/rim studio lights.
4. **Expression mixer and audio lip-sync.** Fine-tune individual expression sliders or drop a short voice clip to preview audio-driven puppet animations without a webcam.
5. **One-click sticker and clip export.** Record 3–15 second clips with a transparent background (alpha WebM or crisp GIF) or high-res PNG snapshots ready for Slack, Discord, X or product demos.

## Fit

A showstopping 30–60 second screen recording that blends Jack's React, TypeScript, real-time 3D/WebGPU UI and retro aesthetic interests with a major Google Apache 2.0 model drop from this week.

## How it runs free

Static Vite/React + Three.js app hosted on Vercel's free tier. GMR v4 and GLR v4 are Apache 2.0 TFLite models that run locally on-device (in-browser via TFLite WASM/WebGPU or via a lightweight local bridge on Jack's Mac/RTX 3070 PC); video/GIF capture runs client-side with WebCodecs. Zero servers, zero paid APIs.

## Already-built check

Searched the web, GitHub and npm. VTube Studio and Live2D are desktop apps requiring pre-rigged avatar packs; GitHub has only two tiny early demos (`LatVAlY/mediapipe-gnm-face-puppet` at 11 stars and `edualvarado/gnm-webcam-puppet`). Nothing widely adopted turns a single photo into a stylized, shareable browser 3D reaction studio using GMR v4. npm name `mug-rig` is free.
