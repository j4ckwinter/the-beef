---
status: found
found: 2027-01-01
title: smau scroll
pitch: A free studio for social-media AU writers that turns a story told in texts, tweets and DMs into a scroll-driven web story, where messages land, typing bubbles pulse and timelines fill in as the reader scrolls, like an interactive news feature.
demo: A writer pastes a few screenshots from an existing smau, the app converts them on-device into editable chats and posts, they drag in a plot-twist reply, hit publish, and the recording cuts to a phone scrolling the shared link as a group chat and a fake timeline play out in sync with the scroll, ending on the reader's reaction bar.
sources:
  - https://x.com/spidey_cedes/status/2138085386211725574  # posted 2026-12-30
  - https://x.com/femhyeonjju/status/2138995684162613418  # posted 2027-01-01
---

A smau reader wished for a website where a smau reads like a real timeline you scroll through, in the style of scroll-driven news features, instead of a stack of screenshots. Another writer asked the smau community which app makes a particular iMessage format, which shows how scattered the tooling is. Today most smaus are screenshots made one by one in phone apps and posted as image threads.

## Rough scope

1. Story model and editor: characters with avatars and handles, and beats of type text message, group chat, tweet, reply, DM, notification or time skip. A React editor with live preview in iMessage, WhatsApp and X-style skins, drag to reorder, and branching later.
2. Screenshot import: drop in existing smau screenshots and convert them on-device into editable beats (Tesseract.js or a small WebGPU OCR model, plus layout rules to tell sent from received bubbles and tweets from texts), so writers bring their back catalogue.
3. Scroll engine: scroll-driven animations (CSS scroll timelines with a JS fallback) so messages arrive, typing indicators run, likes tick up and two phones can play side by side as you scroll. It has to stay smooth on cheap phones, which is a good browser-performance showcase.
4. Publish and read: one shareable link per story, reader reactions and a chapter list, and an export to a single self-contained HTML file writers can host anywhere or post to AO3 or Tumblr as a link.
5. Polish: themes per fandom, dark mode, accessibility (a reduced-motion reading mode that lays it out as a plain transcript) and an OG image generator so shared links look good on X.

## Fit

A real-time, animation-heavy React app where scroll performance is the product, in a very active online community that shares things. It's frontend first, with a small on-device AI piece.

## How it runs free

A static Next.js app on Vercel's free Hobby tier. OCR runs in the browser. A published story's text is stored as compressed JSON in the share link, or in a free-tier store (a Vercel-hosted KV/Blob or Supabase free tier) with a size cap for uploaded pictures, and the HTML export needs no hosting at all. No paid APIs.

## Already-built check

Checked web, npm and GitHub on 2027-01-01. The nearest tools are au.jeanverseis (a browser studio that turns an AU into a playable fake smartphone, with paid plans), the Feedverse SMAU and roleplay app (live roleplay on a fake feed), and screenshot makers like Social Maker, Twinote and Postfully. None of them does a scroll-driven reading format or imports existing screenshots, and all are small, niche products. GitHub search for smau turns up nothing relevant. The npm name `smau-scroll` is free.
