---
status: found
found: 2026-12-21
title: motion lift
pitch: Drop a short screen recording of any slick UI animation you saw online, click the moving element, and get its real cubic-bezier or spring physics curve overlaid on the video plus clean CSS and Motion code, all on-device in the browser.
demo: Drag a 3-second screen recording of a snappy drawer or card transition into motion lift, click the card once, watch the tracker lock onto its frame-by-frame trajectory and fit a live spring curve, scrub the semi-transparent ghost element sitting dead-on top of the original video to verify the match, then copy the generated CSS keyframes or motion/react snippet.
sources:
  - https://x.com/miggi/status/2132953343085441244  # posted 2026-12-15
---

Figma just launched video-file reference for Figma Motion, proving how much frontend engineers and designers want to turn a quick screen recording of a great interaction into a real animation instead of eyeballing timings by hand. That workflow is locked inside paid Figma, whereas most frontend devs just want to drop a 3-second MP4 from X or their phone and get exact easing curves and production React or CSS code.

## Rough scope

1. **Frame-accurate video scrubber.** Decode dropped MP4/WebM/MOV clips directly in the browser with WebCodecs (fallback to HTMLVideoElement + Canvas) at exact frame boundaries, with trim handles to isolate a single 0.2–3s transition.
2. **Click-to-track element motion.** Click or box-select the moving UI element on the first frame; an in-browser template/optical-flow tracker (WASM/WebGPU) tracks its bounding box, translation, scale, rotation and opacity across every frame, with quick manual anchor nudges if an occlusion occurs.
3. **Curve and spring solver.** Fit both standard `cubic-bezier()` and physical spring parameters (`stiffness`, `damping`, `mass`) to the measured trajectory using non-linear least squares in a Web Worker, showing residual error and an interactive graph editor.
4. **Live ghost-overlay diff.** Render the fitted animation as a live DOM/CSS ghost layered directly over the source video at adjustable opacity and 0.25x–1x playback speed so you can visually confirm the curve matches pixel-for-pixel.
5. **Clean code export.** Export copy-pasteable CSS `@keyframes` / `linear()` spring easing, Web Animations API, or `motion/react` snippets, plus a shareable URL encoding the fitted curve for teammates.

## Fit

Dead-centre of Jack's wheelhouse: React, TypeScript, browser performance, WebCodecs, animation craft and high-craft developer tools. The ghost-overlay match against a real screen recording makes an instantly viral 30-second demo.

## How it runs free

Static Vite/React app hosted on Vercel's free tier. Video decoding (WebCodecs), frame tracking (Canvas/WebGPU/WASM), curve fitting (Web Worker) and live preview all run 100% locally in the browser. Zero uploads, zero paid vision APIs, zero backend.

## Already-built check

Searched the web, GitHub and npm. Figma Motion's video-reference workflow requires paid Figma and outputs Figma prototypes rather than standalone CSS/React code. On GitHub, `KumarSashank/motiscope` (140 stars), `jamsch/video2css` (16 stars) and `woodlats/animation-video-to-code` (1 star, relies on Gemini API) are small niche projects. Nothing widely adopted extracts true spring and bezier curves from a screen recording in the browser with a live ghost-overlay diff and no paid APIs. npm name `motion-lift` is free.
