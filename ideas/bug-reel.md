---
status: found
found: 2026-12-23
title: bug reel
pitch: A local-first React debugging studio powered by Meta's new Muse Glimmer 1.5 that watches your screen recording of a UI bug alongside your local repo, pins the exact glitch frame to the offending React component and state lines, and generates a runnable Playwright repro test plus a shareable HTML bug timeline.
demo: Drop a 15-second screen recording of a flickering modal or broken form into bug reel, point it at your local repo folder, watch Muse Glimmer 1.5 scrub the video locally to pin the exact frame where the layout breaks, inspect the side-by-side timeline linking that frame to the suspect component lines, and export a one-file interactive HTML bug report and Playwright repro test.
sources:
  - https://research.meta.ai/blog/muse-glimmer-1-5  # posted 2026-12-18
  - https://x.com/AIatMeta/status/2134035004175028414  # posted 2026-12-18
  - https://x.com/UnslothAI/status/2134060308536914140  # posted 2026-12-18
---

Meta just open-sourced Muse Glimmer 1.5 under Apache 2.0: a 30B multimodal coding and agent model with native video input and a 1M+ token context window that runs locally on a Mac or single consumer GPU (down to 17 GB RAM via Unsloth GGUF). Frontend engineers constantly receive 20-second screen recordings of UI bugs with zero reproduction steps and spend an hour hunting down which component, race condition or CSS rule misfired. Pairing native local video understanding with a 1M-token view of the actual repository turns raw bug recordings into pinpoint, private root-cause timelines.

## Rough scope

1. **Bug clip + repo workspace.** Drop an MP4/WebM screen recording (plus optional HAR or console log JSON) and pick a local project folder; extract smart keyframe strips around visual changes and index the relevant frontend source tree.
2. **Local Muse Glimmer 1.5 video-to-code analysis.** Send the bug video keyframes/clip and repo context to Muse Glimmer 1.5 running locally via Ollama or llama.cpp, returning structured timestamped observations mapped to exact component files, props and state transitions.
3. **Interactive frame-to-code timeline.** Scrub the video in a clean split-pane React studio where each detected anomaly marker highlights the corresponding source lines, suspected cause and confidence score.
4. **Playwright repro & fix-prompt generator.** Synthesize a runnable Playwright reproduction script from the observed user clicks and assertions, plus a tight handoff brief ready for any coding agent.
5. **Single-file shareable bug dossier.** Export the annotated timeline, keyframe diffs, linked code excerpts and repro steps as a self-contained static HTML file you can attach to a GitHub issue or Slack thread without uploading private source code to third-party servers.

## Fit

Directly targets frontend engineering pain Jack knows inside out, makes real use of his MacBook / RTX 3070 + 32 GB RAM local inference setup, and rides one of the biggest open-weights local model releases of December 2026.

## How it runs free

Local React/Node app (and static viewer hosted on Vercel's free tier for exported reports). All video analysis and code reasoning run completely free and private on local hardware via Meta's Apache 2.0 Muse Glimmer 1.5 GGUF through Ollama or llama.cpp. Zero cloud vision tokens, zero subscriptions.

## Already-built check

Searched the web, GitHub and npm. Jam.dev and Marker.io are paid cloud bug-capture SaaS tools that don't inspect your local codebase against video; GitHub repos like `emanueld92/bug2context` (1 star), `4waiz/Replay2PR` (0 stars), `jchu96/frame-of-mind` (Gemini cloud) and `bramhuiskess/watch-video-skill` are tiny early utilities. Nothing widely adopted offers a local-first video-to-codebase timeline studio built around Muse Glimmer 1.5's native video + 1M context. npm name `bug-reel` is free.
