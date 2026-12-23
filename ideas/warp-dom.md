---
status: found
found: 2026-12-23
title: warp dom
pitch: A visual WebGL and WebGPU shader studio for live HTML and React components powered by Chrome 157's new HTML-in-Canvas API, letting you bend, ripple and genie-transition real interactive UI while typing and clicking inside the warped surface, then export a drop-in React component.
demo: Paste a real sign-up form or pricing card into warp dom, pick a liquid-glass ripple or macOS genie minimize shader, type into the input fields and click buttons while the DOM bends live at 60fps in WebGPU, tweak the shader uniforms and easing curve on a visual timeline, and copy out a self-contained React component with automatic CSS fallback.
sources:
  - https://www.infoq.com/news/2026/12/chrome-html-in-canvas/  # posted 2026-12-22
  - https://x.com/jh3yy/status/2133655627071148449  # posted 2026-12-17
  - https://x.com/WebGL_WebGPU/status/2133564351206260778  # posted 2026-12-17
---

Chrome 157 just shipped HTML-in-Canvas on by default, letting live DOM render directly inside 2D, WebGL and WebGPU canvases while keeping text selection, Tab focus, forms, accessibility and DevTools intact. Viral demos of genie dialogs and rippling HTML forms immediately sparked excitement, yet authoring these effects still means hand-wiring canvas geometry sync, paint events and raw shader math. A visual workbench turns the new browser primitive into something any frontend developer can craft and ship in minutes.

## Rough scope

1. **Live DOM stage.** Load built-in interactive presets (modal dialog, toast stack, checkout card, nav drawer, hero header) or paste custom HTML/Tailwind/JSX into a sandboxed `content="drawable"` canvas stage where inputs, hover states and text selection stay fully live.
2. **Shader and FLIP transition library.** Ship a curated set of parametric WebGL/WebGPU effects—macOS genie minimize, liquid-glass refraction, water ripple on pointer events, cloth fold, page curl and retro CRT bend—with real-time sliders for tension, distortion, refraction and lighting.
3. **Interactive timeline and trigger binder.** Bind effects to real UI triggers (open/close FLIP transition, pointer hover, click impulse, scroll progress) and scrub the animation frame by frame with live FPS and draw-call telemetry.
4. **Live WGSL/GLSL inspector.** Let advanced users tweak the fragment or vertex shader side by side with instant hot-reload and visual pointer-coordinate overlays.
5. **Drop-in React & CSS fallback exporter.** Export a clean, zero-dependency TypeScript React wrapper component plus shader code, complete with feature detection and graceful standard CSS transform fallbacks for browsers without HTML-in-Canvas.

## Fit

Dead centre of Jack's frontend, React, TypeScript and browser-performance wheelhouse, showcasing one of the biggest new Chrome platform APIs of December 2026 in a visually unmistakable 30–60 second demo.

## How it runs free

Static Vite/React app hosted on Vercel's free tier. All DOM rasterization, geometry sync and shader rendering run locally in the user's browser via Chrome 157's native HTML-in-Canvas API and WebGL/WebGPU. Zero backend, zero API keys.

## Already-built check

Searched the web, GitHub and npm. WICG's `html-in-canvas` repo and `html-in-canvas.dev` provide specs and raw examples; Canvas UI (Sep 2026) is a fixed pack of 35 preset components rather than an interactive visual shader/transition studio; GitHub search surfaced only `jing-jiu/mori-studio` (0 stars). Nothing widely adopted lets developers visually author, interact with and export custom HTML-in-Canvas shader transitions. npm name `warp-dom` is free.
