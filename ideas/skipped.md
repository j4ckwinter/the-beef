---
status: picked
found: 2026-12-04
title: skipped
pitch: The Wrapped Spotify won't make: drop in your Spotify data export and get the honest version of your year, with the artists you skip every time, the songs you never finish and your 2am habits, as one story you can share whole with a single link.
demo: Drag a Spotify extended streaming history zip onto the page and a full-screen story plays: total hours, then "the artist you skipped 212 times", the song you bail on at 0:31, your skip rate by hour, the album you started and never finished, and a playful on-device roast; tap share to copy one link, open it in a second window and the whole story plays for a friend, then paste their link to get a side-by-side "who skips harder" comparison card exported as a PNG.
sources:
  - https://x.com/larp__x/status/2128746720741703749  # posted 2026-12-04
  - https://x.com/gogetgoon/status/2128166829864763748  # posted 2026-12-02
---

## What it is

It's Wrapped season, and people keep asking for two things Spotify won't give them: the unflattering stats (who you skip, what you never finish) and a way to share the whole story rather than one tile at a time. Spotify's extended streaming history export already holds every play with how long it lasted and why it ended, so all of this can be worked out in the browser.

## Rough scope

1. Import: drag in the Spotify extended streaming history zip, unzip and parse it in a Web Worker, and build a compact local dataset in IndexedDB. Handle multi-year exports and the unreliable `skipped` flag in older data by falling back to `reason_end` and play length.
2. Stats engine: skip rate per artist, track and album; "bail point" per track (where in the song you usually leave); abandoned albums; listening by hour and weekday; first-listen-to-obsession arcs; year picker.
3. Story player: a full-screen, swipeable, animated story in React with keyboard and touch controls, smooth on a mid-range phone.
4. On-device AI: Chrome's built-in Prompt API (Gemini Nano) writes the roast and slide captions from the computed numbers only, with a WebGPU model through WebLLM as a fallback and plain templates if neither is available.
5. Share whole: compress the story's summary numbers (not the raw history) into the URL fragment so one link replays the full story with no server; paste a friend's link for a comparison card.
6. Export: PNG cards and a short vertical video of the story, recorded in the browser with MediaRecorder.

## Fit

React, TypeScript, animation and browser performance (parsing hundreds of thousands of plays smoothly in a worker), plus on-device AI. Timely, very shareable, and it records well.

## How it runs free

A static site on Vercel's free tier. Everything runs in the browser: parsing, stats, on-device AI (Chrome built-in AI or a WebGPU model), and video export. Shared links carry the summary in the URL fragment, so there is no backend, database or paid API, and nothing leaves the device unless the user shares a link.

## Already-built check

Checked web, npm and GitHub on 4 Dec 2026. stats.fm, the popular one, filters skipped plays out and has no skip-rate view (it's an open feature request on its feedback board). StreamHistory (streamhistory.app) and the small unwrapped repo (rasmusmedj/unwrapped) parse the export in the browser and list most-skipped tracks, but neither does a one-link shareable story, friend comparisons or video export. Spotify itself only shares one slide at a time. The npm name `skipped` is free.
