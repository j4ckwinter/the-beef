---
status: found
found: 2026-12-02
title: neostudio
pitch: A visual studio for Neocities sites that pulls your existing site, lets you edit pages and drop in classic web widgets live, keeps a history of every change, and publishes back in one click, so a personal retro site stops being a hand-coded time sink.
demo: Paste a Neocities API key and watch your current site's files pull into the studio; drag a marquee, a hit counter, a blinkie row and a webring bar onto the page in a live split preview; undo through the change history; hit publish and the real site refreshes with the change seconds later.
sources:
  - https://x.com/i/status/2126374460588752984  # posted 2026-11-27
---

Someone who had just made a Neocities account said hand-coding HTML would wreck them and asked for something that makes the site easy to maintain. The retro personal web is having a moment, and the tools people reach for are either raw code editors or one-shot generators.

## Rough scope

1. Next.js app with a project model; import an existing site through Neocities' free API (list and download files), or start from a template.
2. Visual editor over real HTML: select, edit text and styles inline, drag and drop blocks, with the code view kept in sync both ways.
3. Widget library of classic web parts (marquee, blinkies, stamps, hit counter, webring bar, under-construction gif, guestbook embed) as clean, accessible HTML and CSS.
4. Change history stored locally (IndexedDB) with diff and undo, plus a "what will publish" diff against the live site.
5. One-click publish through the Neocities upload API, with the key kept in the browser.

## Fit

React, real-time editing UI and browser storage, and it lines up with Jack's interest in retro.

## How it runs free

Neocities' API is free on its free tier and is called from the browser with the user's own key. The studio is a static or serverless app on Vercel's free tier, with storage in the user's browser. No AI or paid service needed.

## Already-built check

Searched the web and GitHub on 2026-12-02: NeoCityPlanner (a drag-and-drop canvas editor with a local Node helper for publishing), Cowboy Webmaster and a Retro Site Builder exist as small hobby tools built around a canvas or a single exported HTML file; none I found imports an existing site, edits its real HTML both ways or keeps a publish diff. Neocities' own dashboard is a plain code editor. No npm package named neostudio.
