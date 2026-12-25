---
status: found
found: 2026-12-25
title: shader stage
pitch: A browser and headless-CI visual workbench for WebGPU shaders and procedural 3D scenes built on Vercel's new vgpu, letting you author live WGSL scenes, inspect per-pixel diffs against reference art or past commits, and export a CPU-runnable regression suite.
demo: Open shader stage on a procedural sunset bridge scene built in vgpu, drag camera, lighting and time sliders at 60fps in browser WebGPU, toggle the split-screen pixel-diff heatmap against a reference frame to catch a broken shadow pass immediately, and export a one-command headless vgpu visual test that passes on CPU-only Linux CI.
sources:
  - https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents  # posted 2026-12-24
  - https://github.com/vercel-labs/vgpu  # posted 2026-12-24
  - https://x.com/Yanivzadok/status/2136351233417838959  # posted 2026-12-25
  - https://x.com/realChamith/status/2136294990406160518  # posted 2026-12-25
---

Vercel just open-sourced vgpu, a TypeScript WebGPU library with the exact same rendering API in the browser and Node.js—including a Linux CPU renderer so coding agents and CI pipelines can render and verify real pixels without a GPU. Shaders can compile cleanly while drawing completely broken images, yet there is still no visual studio that bridges live browser authoring with deterministic headless pixel-diff verification.

## Rough scope

1. **Live vgpu scene canvas.** Ship a split-pane React/TypeScript workbench with curated procedural presets (ray-marched landscape, glass refraction card, audio-reactive mesh, particle field) plus a live WGSL/TypeScript editor running directly on `@vgpu/render` at 60fps.
2. **Uniform, camera and keyframe scrubber.** Auto-discover shader uniforms and camera rigs into interactive sliders, colour pickers and a deterministic timeline strip that renders key frames (e.g. `t = 0s, 1s, 2s, 3s`) side by side.
3. **Pixel-diff and reference comparator.** Drop in a reference image or snapshot any earlier revision to inspect split-screen wipe, per-channel RGB delta heatmaps, SSIM similarity scores and bounding boxes around drifted regions.
4. **GPU telemetry and error lens.** Surface WGSL compile diagnostics inline with line highlights alongside live frame time, pass counts and pixel readback probes under the cursor.
5. **Headless CI suite exporter.** Export a self-contained Node/TypeScript `vgpu` visual-regression test bundle (golden PNGs + threshold config + GitHub Actions workflow) that renders and diffs the exact same scene on CPU-only Linux runners.

## Fit

Squarely in Jack's TypeScript, React, browser-performance and developer-tools sweet spot, turning Vercel's headline late-December WebGPU release into a tactile visual tool with an unmistakable 30–60 second demo.

## How it runs free

Static Vite/React app hosted on Vercel's free tier; all live rendering, pixel readback and diff heatmaps run locally in the browser via WebGPU and `@vgpu/render`. Exported headless tests run free in local Node.js or GitHub Actions free-tier Linux runners using vgpu's built-in CPU renderer. Zero backend, zero paid APIs.

## Already-built check

Searched the web, GitHub and npm. Shadertoy and `teaqu/shader-studio` are browser/desktop shader editors with no cross-runtime Node or CPU-CI pixel-diff harness; `vercel-labs/vgpu` (`@vgpu/render`) is the low-level library itself rather than a visual studio. Nothing widely adopted pairs live WebGPU shader authoring with deterministic cross-runtime pixel regression export. npm name `shader-stage` is free.
