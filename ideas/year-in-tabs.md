---
status: found
found: 2026-12-02
title: year in tabs
pitch: A Chrome extension that turns your own browsing history into a Spotify-Wrapped-style year in review, with on-device AI naming your rabbit holes and browsing personality, and nothing ever leaving the browser.
demo: Click the extension icon and a full-screen story plays: total hours online, top sites, your 2am rabbit hole ("37 tabs about cast-iron pans, 14 March"), the month you switched from one AI tool to another, a topic map that clusters by itself, and a browsing personality card; swipe to the end and export the card as a PNG and a 10-second vertical video ready to post.
sources:
  - https://x.com/i/status/2128185344189485509  # posted 2026-12-02
---

Someone on X wished out loud that Chrome had its own Wrapped. It's December, Wrapped season, and everyone already has years of history sitting in their browser that nobody turns into anything fun.

## Rough scope

1. MV3 extension shell (React + Vite), reads `chrome.history` and visit counts locally, buckets by domain, hour, weekday and month.
2. Topic clustering of page titles on device: Chrome's built-in Prompt API (Gemini Nano) where available, with a small WebGPU embedding model (transformers.js) as the fallback, then naming each cluster.
3. Story engine: 10-12 animated full-screen slides (top sites, streaks, late-night sessions, biggest rabbit hole, tool switches, personality), tuned to stay smooth at 60fps.
4. Export: shareable PNG card and a short vertical video recorded in the browser (canvas + MediaRecorder), plus a privacy mode that hides domains you pick.
5. Polish and a landing page on free Vercel hosting with a sample (fake-data) wrap.

## Fit

React, animation and browser performance work, plus on-device AI in the browser. Very shareable in December.

## How it runs free

Everything runs in the user's browser: history via the extension API, AI via Chrome built-in AI or a WebGPU model downloaded once, video export via MediaRecorder. No server, no accounts, no paid APIs. The landing page is a static site on Vercel's free tier.

## Already-built check

Searched the web, the Chrome Web Store trackers and GitHub on 2026-12-02: Browser Wrapped (about 5 users), History Wrap (about 10 users), Internet Wrapped and a 2-star student project (comp195 chrome-wrapped) exist. All are small and stick to domain counts and screen time; none does on-device topic clustering, rabbit holes or video export. No npm package named year-in-tabs.
