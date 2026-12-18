---
status: found
found: 2026-12-18
title: human cut
pitch: A Chrome extension that scores YouTube videos entirely on-device for AI-slop signals across script cadence, synthetic voice artifacts and upload-factory patterns, showing a clear breakdown badge and letting you dim or filter them out.
demo: Scroll a YouTube home feed and search results as thumbnails get clean human/AI-signal badges, click a flagged video essay to see the live breakdown (synthetic TTS prosody score, repetitive LLM-style transitions highlighted in the transcript, 18 uploads/week cadence), slide the filter threshold to grey out AI slop across the feed, and export a shareable channel card.
sources:
  - https://x.com/alteredspam/status/2133415520636674142  # posted 2026-12-17
  - https://x.com/lmedinas/status/2133574421474648452  # posted 2026-12-17
---

Viewers on X keep complaining that YouTube video essays and recommendations are overrun with AI-written scripts and synthetic voiceovers, wishing YouTube forced clear labels or gave them a button to hide AI-generated videos. YouTube's self-disclosure tag is rarely ticked by content farms, so viewers are left guessing.

## Rough scope

1. **Three-signal on-device scorer.** Combine three transparent, client-side signals rather than a black-box guess: (a) transcript analysis on YouTube's public captions using Transformers.js or Chrome built-in AI to spot LLM cadence and formulaic transitions, (b) live audio prosody and spectral artifact checks via Web Audio + a small ONNX model running in WebGPU/WASM while a video plays, and (c) channel-factory heuristics (upload velocity, title-template repetition, stock-style thumbnail clustering).
2. **Feed badges and inspector.** Inject unobtrusive badges on YouTube thumbnails and a side-panel inspector on the watch page that highlights exact flagged transcript lines and voice segments so users can judge for themselves.
3. **Filter controls.** One-click modes to label only, dim flagged thumbnails or hide videos above a user-chosen threshold, plus per-channel allow/block overrides stored locally in IndexedDB.
4. **Channel report card.** Generate a shareable PNG summary card for any channel showing its breakdown across recent uploads, with zero server tracking.

## Fit

Real-time browser extension UI, on-device AI (Transformers.js + ONNX WebGPU + Web Audio), browser performance so scrolling YouTube stays 60fps, and an itch that resonates instantly with anyone watching YouTube.

## How it runs free

Chrome extension + static landing/docs page on Vercel's free tier. All transcript scoring, audio classification and caching run locally in the browser (Transformers.js, ONNX Runtime Web, Chrome built-in AI, IndexedDB). Reads only the YouTube pages and captions already loaded in the user's tab. No paid APIs, no user accounts, no external server.

## Already-built check

Searched the web, Chrome Web Store, GitHub and npm. Slop Shield on the Chrome Web Store has 9 users and only hides videos already self-labelled "Made with AI"; KillSlop, Hide AI Slop, SkipSlop, SlopStop and NikoboiNFTB/DeSlop are small or blocklist-only; MauroPello/stop-the-slop is a niche open-source script detector; alexzomai/slop-block requires a user's own paid API key. No widely adopted extension combines on-device transcript, synthetic-voice audio and channel-cadence signals with transparent explanations. npm name `human-cut` is free.
