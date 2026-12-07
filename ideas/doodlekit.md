---
status: found
found: 2026-12-07
title: doodlekit
pitch: Photograph a notebook page of icons you sketched and get back a matching, production-ready icon family (same grid, same stroke, named) as React components, an SVG sprite and a publishable npm package, using Baidu's new open Unlimited-SVG model running locally.
demo: Drop a phone photo of a notebook page with 12 doodled icons; each doodle gets boxed and redrawn as a clean SVG one by one; drag one slider and they all snap to a 24px grid and 1.5px stroke so they suddenly look like one family; toggle outline and filled, rename two, click export and paste `<HomeIcon />` into a running React app where it renders straight away; end on the generated package page showing all 12.
sources:
  - https://x.com/i/status/2127594465800204412  # posted 2026-12-01
  - https://x.com/i/status/2127642642498666781  # posted 2026-12-01
  - https://huggingface.co/baidu/Unlimited-SVG  # released 2026-12-01
---

## The release

On 1 December Baidu open-sourced ERNIE Unlimited-SVG (MIT), a model that redraws an image as structured, editable SVG instead of tracing pixels, with about 0.5B active parameters so it runs locally (links above). Pixel tracers turn a hand-drawn icon into a lumpy mess of paths; a model that understands the shape can redraw it cleanly. That makes "sketch your icons on paper, ship them as a library" realistic for the first time.

## Rough scope (about a week of agent work)

1. Page splitter: find each doodle on a photographed page in the browser (contour detection with OpenCV.js), with boxes the user can adjust, plus perspective and lighting correction for phone photos.
2. Local inference server: a small Python HTTP service running Unlimited-SVG quantised on Jack's RTX 3070, streaming each SVG back as it is generated. When no server is reachable, fall back to in-browser tracing (vtracer WASM) so the app still works.
3. Normalising engine in TypeScript: fit every icon to one viewBox and grid, unify stroke width and caps, simplify paths (SVGO), balance optical size, and derive filled variants from outlines.
4. Editor: grid overlay, before and after against the sketch, per-icon tweaks, and suggested names from Chrome's built-in Prompt API reading each icon image.
5. Exporters: typed, tree-shakable React components, an SVG sprite, Iconify JSON, Figma-pasteable SVG, and a ready-to-publish npm package scaffold with a docs page listing every icon.
6. Demo recording and README.

## Fit

TypeScript-heavy SVG geometry, a React editor, a code generator for React packages and local AI on his own GPU: a design-meets-dev-tools product that shows off well in a short clip and rides a fresh release.

## How it runs free

Unlimited-SVG is MIT-licensed open weights. Its BF16 weights are about 6.7 GB, and the repo's first pull request reports 4-bit inference in roughly 3.3 to 4.1 GB of VRAM, which fits the RTX 3070's 8 GB. Name suggestions use Chrome's free on-device model, the fallback tracer runs in the browser, and the web app is static on Vercel's free tier. No paid API anywhere.

## Already-built check (7 Dec 2026)

Searched the web, npm and GitHub. Small tools do pieces of it: vectorize-image.app's sketch-to-SVG and potrace-based repos trace drawings, and Vectorio's batch generator, iconbundler, and GitHub projects iconify-react and icomp turn SVGs you already have into React icon libraries. Vectorizer.ai and Illustrator's Image Trace are widely used, but they are general one-image vectorisers that trace pixels and do not make a consistent icon family or package. Nothing popular goes from a sketched page to a matched, published set. The npm name `doodlekit` is free (`doodle-kit` is taken, so keep the unhyphenated name).
