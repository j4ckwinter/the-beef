---
status: found
found: 2026-12-02
title: logo alive
pitch: Drop in a flat PNG logo and get back an animated, layered SVG intro as a React component, using Baidu's new open Unlimited SVG model on your own GPU to rebuild the logo stroke by stroke so every part can move on its own.
demo: Drag a PNG logo onto the page; about 15 seconds later the clean SVG appears with each shape listed as its own layer; pick "draw on", "assemble" or "bounce in" and watch the logo animate live; scrub the timeline, tweak one layer's delay, then copy a ready React component and see it play in a blank Vite app.
sources:
  - https://x.com/i/status/2127642642498666781  # posted 2026-12-01
  - https://x.com/i/status/2127594465800204412  # posted 2026-12-01
---

Baidu released ERNIE Unlimited SVG on 1 December 2026: an open, MIT-licensed image-to-SVG model with about 0.5B active parameters that rebuilds an image as separate editable layers rather than tracing pixels. Separate, sensible layers are exactly what an automatic logo animator has always lacked.

## Rough scope

1. Local inference service on Jack's RTX 3070 PC running the open weights from Hugging Face (BF16-capable on Ampere), behind a small Node API.
2. Web app (React) that uploads an image, shows the returned SVG and its layer tree, and lets you rename, merge and reorder layers.
3. Animation presets generated from layer geometry: stroke draw-on, staggered assemble, scale and bounce, colour fill sweep, all respecting prefers-reduced-motion.
4. Timeline editor with per-layer delay and easing, smooth at 60fps using CSS and Web Animations rather than heavy JS.
5. Export as a typed React component, plain animated SVG, and a GIF or MP4 recorded in the browser.

## Fit

React, animation and browser performance, built on a big-company release from this week.

## How it runs free

The model runs locally on the 3070 PC with open weights, so there is no API bill. The front end is free on Vercel or runs locally, talking to the local inference API. Video export happens in the browser.

## Already-built check

Searched the web, npm and GitHub on 2026-12-02: Animate My Logo, SVG Animation Generator, Easymotion and vizGPT's logo animator do PNG-to-animated-SVG online, but they are small hosted web tools with their own tracers, and none I found exports a React component or runs locally and free on open weights. SVGator and LottieFiles are popular but need an SVG or Lottie file to start from and are manual animation editors. No npm package named logo-alive.
