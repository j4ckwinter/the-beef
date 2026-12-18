---
status: found
found: 2026-12-18
title: shot reel
pitch: A local-first browser storyboard and animatic studio built on Hugging Face's new Diffusers.js, turning rough beat sheets or sketches into 1-step WebGPU frames, short motion clips and an original backing track with zero API keys.
demo: Type four scene beats into a sleek timeline, watch Diffusers.js generate matching storyboard panels in one step on WebGPU using Qwen-Image 2.1, animate the hero shot with Wan 2.1, lay down a mood-matched ACE-Step 1.5 backing track, scrub the cut on the timeline, and export a 15-second MP4 animatic plus a shareable beat-board URL.
sources:
  - https://huggingface.co/blog/diffusersjs  # posted 2026-12-15
  - https://x.com/linoy_tsaban/status/2132938771142488545  # posted 2026-12-15
---

Hugging Face just shipped Diffusers.js on December 15, 2026, bringing eight diffusion model families—including 1-step Qwen-Image 2.1, Wan 2.1 video and ACE-Step 1.5 music—straight into the browser via WebGPU kernels with no server or API key. That unlocks a genuinely creative, offline-first storyboard and animatic studio that previously required pricey cloud credits per frame.

## Rough scope

1. **Beat board and sketch canvas.** A clean React workspace where you write scene beats (or doodle rough framing on a canvas), pick a consistent visual style and aspect ratio, and lock seeds across shots.
2. **In-browser WebGPU generation.** Wire up `@huggingface/diffusers` with 1-step Qwen-Image 2.1 (or FLUX.3 Klein) for fast storyboard panels, optional Wan 2.1 motion passes on hero shots, and ACE-Step 1.5 for a mood-matched backing track—all running in a Web Worker with clear model-download progress and OPFS caching.
3. **Timeline editor.** Drag shot durations, add camera pans/zooms (Ken Burns motion for still panels), place beat markers against the generated audio waveform, and add subtitle/dialogue cards.
4. **Export and share.** Render a real MP4/WebM animatic in the browser via WebCodecs (or FFmpeg.wasm fallback), plus export a shareable read-only storyboard link (layout + prompts/seeds in URL/JSON) without needing a backend.
5. **Graceful fallback.** Detect GPU capabilities up front, show clear VRAM/cache budgets, and support connecting to Jack's local RTX 3070 box over LAN for heavier video passes if the laptop GPU is tight.

## Fit

Ambitious, deeply visual React + WebGPU + WebCodecs product built right on top of a major new open-source release. Shows off brilliantly in a 30-to-60-second screen recording.

## How it runs free

Static Next.js/Vite app hosted on Vercel's free tier. All image, video and music generation runs locally on the user's own GPU via Diffusers.js and WebGPU, with weights cached in browser storage (OPFS) straight from Hugging Face Hub. Video assembly uses browser WebCodecs. Zero paid APIs, zero server compute.

## Already-built check

Searched the web, GitHub and npm. Diffusers.js only launched on December 15, 2026, and so far only has Hugging Face's minimal single-prompt demo; existing AI storyboard tools (Boords, Storyboarder.ai, Runway, LTX Studio) are paid cloud SaaS platforms that charge per generation. Nothing popular offers a local-first, zero-API-key browser animatic studio combining 1-step image panels, video and music on WebGPU. npm name `shot-reel` is free.
