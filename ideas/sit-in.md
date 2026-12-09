---
status: found
found: 2026-12-09
title: sit-in
pitch: A practice studio where a local AI band, Google's new Magenta RealTime 3, plays along with whatever you play on your real instrument, follows your tempo and changes, then tells you where you rushed or dragged and turns your best 30 seconds into a clip you can share.
demo: Plug in a guitar and strum four chords; after a beat, drums and bass come in and follow when the player speeds up and switches to a half-time feel; drag a style pad from "funk" towards "shoegaze" and the band changes under the playing; stop, and the session page shows a timeline of where the guitar rushed against the band's groove; click "best take" and an animated waveform clip renders, ready to post.
sources:
  - https://x.com/i/status/2128995812785185211  # posted 2026-12-04
  - https://magenta.withgoogle.com/magenta-realtime-3  # released 2026-12-08
  - https://huggingface.co/google/magenta-realtime-3  # weights uploaded 2026-12-07
---

## The itch and the release

Someone getting back into guitar said they've never got past about a 6/10 and asked whether any app actually helps, ideally one that hears the specific things holding them back (post above). Backing tracks don't listen, and lessons apps grade you against a fixed song.

On 8 December Google DeepMind released Magenta RealTime 3 (MRT3): open weights for a full-duplex audio-to-audio model. It listens to a live instrument or voice and plays bass, drums or other parts along with it, following harmony and rhythm. It predicts 320 ms ahead so it lands in time without a click track. Google only ships a "Hello A2A" demo app for it. The polished Jam and Collider apps are for the older, text- and MIDI-driven MRT2. That leaves room for a real product: a band that listens, plus the practice feedback the post asks for.

## Rough scope (about a week to two of agent work)

1. Local engine bridge: a small Python service wrapping the MRT3 A2A API (`MagentaRTA2AMlxfn`, `a2a_live.py`) that streams audio in and out over a WebSocket or WebRTC to the browser, with latency compensation and a level meter. It also has a "take mode" that runs `a2a_file_to_file` on a recorded take, for machines that can't keep up live.
2. React studio UI: input picker, role toggles (drums, bass, other and their combinations), guidance sliders, and a 2D style pad that blends MusicCoCa text prompts. It shows live waveforms and spectrograms for "you" and "the band", drawn on canvas at 60 fps.
3. Session recorder: separate stems for you and the band in IndexedDB, loop and punch-in, and export as WAV stems.
4. Practice insights in TypeScript: onset and beat tracking (Web Audio plus Essentia.js or Spotify's Basic Pitch in TF.js) compare your timing against the band's groove. That gives rush/drag heatmaps, key and chord detection, and a log of sessions over time showing whether the same spots keep tripping you up. An optional plain-English summary comes from Chrome's built-in Prompt API.
5. Share: pick the best 30 seconds automatically (tightest timing and most energy) and render an animated waveform video with WebCodecs, so nothing is uploaded anywhere.
6. Demo recording and README.

## Fit

This is real-time audio and canvas rendering, a React studio, latency-sensitive streaming between Node/Python and the browser, and local AI on Jack's own machine. It rides a big open release from Google that people are excited about this week, and a clip of a guitar and an AI band locking in shows off well in a short video.

## How it runs free

MRT3's code is Apache 2.0 and its weights are CC-BY 4.0, downloaded once from Hugging Face. Inference runs locally through MLX. Google says live use needs at least an M2 Max or M3 Pro Mac, so check Jack's MacBook first. On a smaller Mac, or on the RTX 3070 PC through the JAX path (Bijan Bowen reports running the official app on Linux: https://x.com/i/status/2130508248075719103), the take mode still adds the band to a recorded take after you play. Timing analysis, AI summaries (Chrome's on-device model) and video rendering all run in the browser, and the static UI can sit on Vercel's free tier. No paid API anywhere.

## Already-built check (9 Dec 2026)

Searched the web, npm and GitHub. Google's own MRT3 release ships only the Hello A2A demo app; its Jam and Collider apps use MRT2 and are steered by text or MIDI, not by your playing. Small "band that listens" products exist: Mehearsal (beta), Jam It Bro (waitlist), TabFollower and Oslyn. Positive Grid's Spark Smart Jam is the best-known, but it only works with Spark amps, learns from a few bars and then loops a backing, and gives no timing feedback. Yousician and open-source Guitar-Trainer score you against fixed songs and don't play along with what you improvise. Nothing popular combines a live, open, local listening band with practice insights and shareable clips. The npm name `sit-in` is free (`sitin` is taken, so keep the hyphen).
