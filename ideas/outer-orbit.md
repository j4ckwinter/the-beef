---
status: found
found: 2026-12-21
title: outer orbit
pitch: An anti-algorithm cultural discovery radar that maps your taste in the browser and deliberately pulls high-craft films, music, interviews and articles from the furthest edge of free public archives instead of feeding you more of the same.
demo: Paste five things you've been watching or reading lately, watch your taste cluster appear at the centre of a 2D radar, drag the orbit slider from "familiar" out to "outer orbit", click a distant blip to play a 1984 archival inventor interview or a Mongolian folk recording alongside a short "why this is far from your bubble" note, then copy today's orbit link to share with a friend.
sources:
  - https://x.com/sonuv_dev/status/2134298153147048231  # posted 2026-12-19
---

Someone on X summed up a growing frustration with modern feeds: every recommendation engine traps you in tighter loops of what you already like, when the magic of the web used to be stumbling onto a musician from Mongolia, an obscure documentary about ants, or a 40-year-old interview with an inventor. Building the opposite of a recommender — one that uses embeddings to maximize distance while keeping quality high — turns public cultural archives into a genuinely fun daily habit.

## Rough scope

1. **Private taste centroid.** Let users seed their current bubble with a few free-text topics, pasted links, or an optional local Spotify/YouTube/Wikipedia export. Compute a taste vector completely in-browser using a small Transformers.js WebGPU/WASM embedding model so nothing personal leaves the device.
2. **Curated public-archive connectors.** Fetch high-craft items from free, keyless public APIs: Internet Archive (archival documentaries, radio interviews, vintage TV), Wikipedia Featured Articles, Wikimedia Commons (field recordings & world music), and the Metropolitan Museum of Art Open Access API.
3. **Maximal-distance radar UI.** Plot candidate artifacts on an interactive 2D polar radar by semantic distance from the user's centroid, with an orbit slider ("adjacent", "unfamiliar", "outer orbit") and format filters (watch, listen, read, look) so you can tune how weird you want to go.
4. **Built-in media player and contrast card.** Play audio/video and read excerpts right inside the app, paired with a crisp one-line explanation of how the item sits at the opposite pole of your usual interests, plus a "keep" shelf stored in IndexedDB.
5. **Shareable orbit postcards.** Encode a curated 3-item "today's outer orbit" bundle into a compact URL or exportable image card so friends can compare how far outside their bubbles they went.

## Fit

Distinctive, playful interactive data-viz and real-time UI in React/TypeScript, on-device browser embeddings, and broad consumer shareability that demos effortlessly in under 45 seconds.

## How it runs free

Static React/Vite app hosted on Vercel's free tier. Taste embeddings run locally in the browser via Transformers.js (WebGPU/WASM). Content comes exclusively from free, public, no-key cultural APIs (Internet Archive Advanced Search, Wikipedia REST API, Wikimedia Commons, Met Museum Open Access API). Saved items stay in browser IndexedDB and shareable postcards live in the URL.

## Already-built check

Searched the web, App Store, GitHub and npm. Marginalia Search is a niche indie search engine for small web pages; "Serendipity: Discover the Web" is a small iOS link-roulette app; StumbleUpon shut down years ago and Mix is a conventional interest-matching feed. No widely adopted product computes an on-device taste vector to purposefully surface maximally distant, curated public-archive media on an interactive distance radar. npm name `outer-orbit` is free.
