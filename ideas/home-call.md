---
status: found
found: 2026-12-18
title: home call
pitch: Swap dull TV sports commentary for your favourite local radio broadcaster on any live stream or telly, automatically locked to the exact millisecond via crowd and whistle sync.
demo: Play a live football stream in Chrome with bland network commentary, open home call, pick the local radio stream, tap once on a whistle (or hit auto-sync), watch the waveform lock onto the 34.2-second offset as TV commentary fades out and the local call lands dead-on with a goal, then copy a match-sync link for mates.
sources:
  - https://x.com/aeisberg/status/2133727116067766545  # posted 2026-12-18
---

A fan on X wished they could stream their team's beloved local radio caller over a national ESPN broadcast without the commentary being thirty seconds ahead of the picture. Every sports fan knows the pain: radio beats streaming TV by 20 to 60 seconds, and manual sliders drift every time the video buffers.

## Rough scope

1. **Web Audio ring-buffer delay engine.** Delay any live internet radio stream in the browser up to 120 seconds using an AudioWorklet ring buffer, with clean scrubbing, instant ±100ms keyboard nudges and drift-free playback.
2. **Station directory and browser mixer.** Search free public radio streams via the Radio Browser API (no key needed) or paste any HLS/Icecast URL. A companion Chrome extension captures the live match tab's audio, ducks or mutes the TV commentary, and blends the delayed radio feed cleanly over a subtle crowd bed.
3. **Auto-sync and tap-to-lock.** Two fast ways to lock sync: tap once when a whistle or kickoff happens on radio and again on TV, or let an on-device cross-correlation detector listen to both streams (or the phone mic for a living-room TV) to snap onto crowd roars and whistles automatically.
4. **Match-sync links.** Encode the station, fixture and current offset into a shareable URL (or lightweight WebRTC room) so mates watching the same broadcast can lock in with one click.
5. **Polish.** Saved team-station presets, quick mute-during-ad-breaks toggle, and a living-room mobile mode.

## Fit

Real-time Web Audio engineering, Chrome extension and React UI craft, browser performance under continuous audio buffering, and Jack's football interest. The before-and-after demo is immediately obvious in 30 seconds.

## How it runs free

Static Vite/React web app hosted on Vercel's free tier plus an unpacked/Chrome Web Store extension. Audio buffering, cross-correlation sync and mixing all run locally in the browser with Web Audio API and AudioWorklet. Station discovery uses the free, open Radio Browser public API (no key). Share links hold state in the URL. No paid APIs, no server storage.

## Already-built check

Searched the web, Chrome Web Store, GitHub and npm. PlayDelay (playdelay.net) covers only US college football and basketball with a manual slider; The ACCurate Syncer on Chrome Web Store is small and limited to iHeart Radio; dougdale/radio_delay and daansystems/radiodelay on GitHub are small manual audio-delay utilities. Nothing widely adopted offers automatic crowd/whistle alignment, Chrome tab-audio mixing and shareable match-sync links. npm name `home-call` is free.
