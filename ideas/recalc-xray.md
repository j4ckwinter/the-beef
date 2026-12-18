---
status: found
found: 2026-12-18
title: recalc xray
pitch: Record any janky interaction on a live web app and see a frame-by-frame heatmap of which DOM nodes were invalidated by expensive CSS selectors like :has(), then test a scoped replacement rule live with before-and-after frame times.
demo: Open a real React app that stutters when typing or hovering, hit record in the extension, scrub through the captured frames as invalidated elements light up red with the offending :has() selector and millisecond cost beside them, click live rewrite to swap in a scoped class, re-record and show frame time drop from 28ms to 3ms, then share the trace link.
sources:
  - https://x.com/diegohaz/status/2131852910430679066  # posted 2026-12-12
---

A well-known React library maintainer vented on X that modern CSS :has() selectors keep showing up as the hidden culprit behind nasty UI performance regressions, to the point where replacing them with plain JS is faster. Finding which selector actually blew up style recalculation on a complex page is still miserable.

## Rough scope

1. **Interaction recorder.** A Chrome DevTools / debugger extension that captures a short user interaction (typing, hovering, opening a drawer) with Chromium's selector-stats tracing, DOM mutation log and frame screenshots.
2. **Visual invalidation heatmap.** Replay the interaction frame by frame in a React workbench. Paint every invalidated DOM node directly onto the captured frame, colour-coded by recalc cost, and draw the invalidation chain from the mutated node up to the matching :has() or broad ancestor selector.
3. **Selector blame table.** Rank selectors by total ms, match attempts, invalidation blast radius and frames dropped, flagging classic footguns (unconstrained :has(), universal descendants, attribute selectors on high-churn containers).
4. **Live rewrite sandbox.** Suggest a narrower selector or data-attribute replacement (heuristics plus optional Chrome built-in AI / local model on the RTX 3070), hot-swap the rule into the live page, re-run the interaction and display a side-by-side before/after flamegraph.
5. **Shareable trace.** Export a self-contained HTML or compressed URL snapshot of the trace so engineers can attach proof to a PR or issue.

## Fit

Dead centre of Jack's frontend, React, browser performance and dev-tools wheelhouse. Visually dramatic 30-to-60-second demo where a red-hot janky page turns cool green in one click.

## How it runs free

Chrome extension + static React trace viewer hosted on Vercel's free tier. Capture uses Chrome's built-in Debugger / Tracing APIs locally in the user's browser. Analysis and heatmap rendering run client-side in TypeScript; optional rewrite explanations use Chrome's built-in AI or a local model on Jack's RTX 3070. No backend, no paid APIs.

## Already-built check

Searched the web, Chrome Web Store, GitHub and npm. Chrome DevTools has a built-in "Enable CSS selector stats" checkbox, but it buries raw numbers in a dense table with no visual DOM heatmap, no frame-by-frame invalidation replay and no live rewrite comparison; cssstats only inspects static CSS files; GoogleChromeLabs/css-selector-benchmark is an offline Puppeteer microbenchmark suite. Nothing popular provides visual style-invalidation heatmaps and live before/after rewrites. npm name `recalc-xray` is free.
