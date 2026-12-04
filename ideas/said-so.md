---
status: found
found: 2026-12-04
title: said-so
pitch: A Chrome extension that follows the links behind every number in the article you're reading, finds the passage it came from, and shows when the claim drifted on the way, like "8 in 10 would pay" turning into "8 in 10 paid".
demo: Open a blog post full of stats and click the said-so icon; each number gets a coloured underline as the extension follows its link; hover one to see the sentence side by side with the source passage it came from; a red one opens a chain view showing the stat changing across three hops (blog, news story, original survey) with the changed words highlighted; finish on the page's score card, exported as a PNG.
sources:
  - https://x.com/hellodouglim/status/2128704351304872422  # posted 2026-12-04
  - https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/  # posted 2026-12-01
---

## What it is

Google DeepMind has just shipped a citation checker inside Antigravity that puts each claim beside the passage it rests on, but it's aimed at scientific papers in a paid agent workbench. The everyday version of the problem is stats that change a little with every retelling. said-so does that check on any web page, on-device, and draws the chain of retellings, so you can see exactly where a number went wrong.

## Rough scope

1. Claim finder: pull out sentences with numbers, percentages and quotes, plus the link each one points to, from the article.
2. Source fetcher: fetch linked pages (and PDFs with pdf.js) from the extension's background worker, cache them, and follow up to three hops when a source itself cites another.
3. Matcher: rank passages with an on-device embedding model (transformers.js on WebGPU), then have Chrome's built-in Prompt API (Gemini Nano) label each pair as supported, drifted (with the words that changed), or not found.
4. Overlay UI: underlines in the page, side-by-side hover cards, a chain view of the hops, and a per-page score card.
5. Share: export the chain view and score card as PNGs, and add a "check this page" link that opens the extension's report.

## Fit

A browser extension in React and TypeScript with on-device AI, close to Jack's AI and dev-tools credibility, and timely next to DeepMind's release.

## How it runs free

It all runs in the user's browser: Chrome built-in AI (Gemini Nano) and a WebGPU embedding model through transformers.js, fetching public pages directly. No server, API keys or paid models. The landing page is a static site on Vercel's free tier.

## Already-built check

Checked web, npm and GitHub on 4 Dec 2026. DeepMind's checker covers scientific citations inside Antigravity, not web pages. Small tools exist: VeraCita (a hosted verification product), the Verity extension (looks for other sources on the web rather than the linked one), DoppelCheck (open source, uses hosted LLMs), CiteLock (checks against sources you paste in) and the according to extension for journalists. None checks the page's own links on-device or draws the chain of hops. The npm name `said-so` is free.
