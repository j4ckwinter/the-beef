---
status: found
found: 2026-12-16
title: shelf sense
pitch: Point your phone at a shelf of films in a shop or a friend's house and every spine lights up with how much you'll love it, scored on-device against your own Letterboxd ratings, so you stop gambling on what to watch.
demo: Pan a phone across a row of Criterion spines; each title gets a coloured badge (92%, 41%, ...) as it is recognised, tap the top one to see why ("you rated 3 other Wong Kar-wai films 4.5+"), then share the shelf as a ranked card.
sources:
  - https://x.com/Jah_car_rah/status/2133247410725957824  # posted 2026-12-16
---

Someone on X described standing in the Criterion section of a bookshop wishing they could tell which films they would actually love, because they have little energy for films and each pick has to land. That is the itch: a shelf scanner that knows your taste, not just a film's general rating.

## Rough scope

1. **Taste profile.** Import a Letterboxd CSV export (ratings, likes, watchlist). Enrich each film with free TMDB metadata (director, cast, genres, keywords, overview) and build a taste model in the browser: text embeddings with Transformers.js plus a small regression over your ratings. Show a "your taste" page (directors, eras and moods you over-rate).
2. **Shelf scanning.** Mobile web camera view. Detect spine/cover text regions and OCR them on-device (Tesseract.js or a WebGPU OCR model via ONNX Runtime Web), fuzzy-match against TMDB search, and track titles across frames so badges stick to spines as you pan.
3. **Scoring and explanations.** Score each recognised film against the taste model, with a one-line reason drawn from your nearest rated films; flag ones already watched or on your watchlist.
4. **Share.** Export the shelf as a ranked image card and a link (state in the URL, no server database).
5. **Polish.** Offline caching of your profile, low-light handling, a desk mode for photographing a whole shelf at once.

## Fit

Real-time camera UI, browser performance (on-device OCR and embeddings at frame rate), on-device AI, and a very shareable 30-second demo. TypeScript and React end to end.

## How it runs free

Static Next.js/Vite app on Vercel's free tier. OCR, embeddings and scoring all run in the phone's browser (Tesseract.js / ONNX Runtime Web / Transformers.js). Film data comes from TMDB's free API (free key for non-commercial use). Letterboxd data comes from the user's own export file. No paid APIs, no accounts, nothing stored server-side.

## Already-built check

Searched the web, app stores and npm for shelf or camera film recommenders tied to personal ratings. RateSnap (ratesnap.app) identifies one title from a photo and shows public IMDb/RT/Metacritic scores, not your taste, and is small; DVD Shelf: FilmStacks, Dead Media and iCollect Movies are collection catalogues; letterboxd.samlearner.com recommends from your Letterboxd profile but has no camera or shelf scanning. Nothing popular scores a whole physical shelf against your own ratings. npm name `shelf-sense` is free.
