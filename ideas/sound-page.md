---
status: found
found: 2026-12-23
title: sound page
pitch: Turn any song into an interactive, illustrated book you can read with your eyes—splitting stems, lyrics, chords and energy curves into spatial chapters on-device so you can skim a track like pages, jump to any bar and solo any instrument.
demo: Drop an MP3 into sound page, watch it unpack into a spread of readable song chapters (Intro, Verse, Chorus, Bridge) with flowing lyric typography, colour-coded instrument ribbons and tension peaks, click a phrase on page two to jump straight there, solo the bassline with one tap, and share an interactive music-page card.
sources:
  - https://x.com/noeisgirl/status/2133383020547567665  # posted 2026-12-17
---

A post on X captured a strangely relatable itch: wishing you could read music the way you read a book—jumping around phrases, flipping pages, following how a song builds with your eyes without needing conservatory sight-reading skills. Standard audio players trap songs inside a flat 1D scrubber bar, and lyrics apps strip away everything happening in the arrangement. Turning a track into a browsable, typographic spatial book lets listeners actually see and navigate the architecture of their favourite songs.

## Rough scope

1. **Client-side audio unpacking.** Drop any local MP3, WAV or FLAC file; decode via Web Audio API and run on-device beat grid, structural sectioning (intro/verse/chorus/bridge), harmonic tension and stem separation (vocals, drums, bass, other) via WebGPU/ONNX models.
2. **Spatial book layout engine.** Render each song section as a clean typographic page spread where synced lyrics (or melodic contour lanes for instrumentals) flow across bars alongside visual ribbons for each stem's loudness, density and pitch centre.
3. **Click-anywhere reading and stem soloing.** Click any lyric phrase, drum fill or energy crest on any page to jump playback instantly with smooth crossfading, and toggle solo/mute on individual instrument ribbons while reading along.
4. **Margin notes and motif highlighting.** Automatically call out recurring hooks, key changes and dynamic drops in the page margins, and let users pin their own timestamped notes onto specific phrases.
5. **Shareable interactive music-page poster.** Export a high-resolution SVG/PNG print poster of the whole song's visual spread or a short animated 15-second reading-along clip via Canvas/WebCodecs.

## Fit

Born directly from a vivid personal wish on X, and an ideal showcase for Jack's eye for typographic React UIs, real-time Web Audio / Canvas performance and shareable creative web tools.

## How it runs free

Static Vite/React app hosted on Vercel's free tier. Audio decoding, beat/energy analysis, lightweight stem separation (ONNX/WebGPU) and lyrics alignment run 100% client-side in the browser (with optional local RTX 3070 acceleration for heavy stem models). Free public APIs (like LRCLIB) can optionally fetch synced lyrics for known tracks. Zero paid APIs, zero server storage.

## Already-built check

Searched the web, GitHub and npm. Musicalysis and PlayScore 2 target traditional sheet-music notation; Lyssna displays plain synced Spotify lyrics without structural or stem visualization; GitHub returned zero matching repos for a visual stem-and-chapter music book. npm name `sound-page` is free.
