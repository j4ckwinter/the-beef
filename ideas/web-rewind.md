---
status: found
found: 2026-12-16
title: web rewind
pitch: A browsable museum of the 1995-2010 web where you pick a year and surf real archived sites inside period browser chrome, with broken images, dead links and missing pages repaired from the nearest surviving snapshots and every repair labelled.
demo: Turn a dial to 1999, land on a GeoCities-era page in a Netscape-style window, click through links that would 404 on the Wayback Machine but get rerouted to the nearest snapshot (a small "restored from 2001" tag appears), hit "surf" to hop through a webring of related old sites, then share a link to the exact tour.
sources:
  - https://x.com/sonuv_dev/status/2133107909102116968  # posted 2026-12-16
---

A developer on X asked for an AI-powered internet museum: take archived websites from 1995-2010, fix their broken links and missing pieces, and make old web experiences usable again before that culture fades. This is that, built as a fun, shareable time machine rather than a research tool.

## Rough scope

1. **Time-travel browser.** A React shell with period browser chrome (Netscape/IE skins per era) that loads archived pages through a small proxy over the Internet Archive's free Wayback and CDX APIs, rewriting links so navigation stays inside the chosen year.
2. **Repair engine.** For every broken image, script, stylesheet or link, query the CDX index for the nearest capture in time and swap it in; Flash content plays through Ruffle. Each repair gets a visible "restored from <date>" tag, and a repair report per page.
3. **Surf mode and webrings.** A "surf" button that hops between related old sites (link graph from the archived pages themselves plus local-model topic tagging), recreating webrings and directories like the old Yahoo! categories.
4. **AI curator.** A local model (Qwen4 or similar via Ollama on Jack's RTX 3070 for the build, with Chrome built-in AI for visitors) writes short museum placards for each site: what it was, its era, why it mattered. Placards are cached as static JSON so visitors never need the model.
5. **Share.** Deep links to a page at a date, and shareable "tours" (a sequence of stops) as URLs.

## Fit

Jack's retro interest, frontend craft (period UI recreated in modern React), browser performance (heavy rewriting and lazy repair), and AI used carefully, with every repair labelled. Easy to show off in a 30-60 second recording.

## How it runs free

Vercel free tier hosts the app and a lightweight edge proxy; the Internet Archive's Wayback/CDX APIs are free and public (cache responses and keep request rates modest). Ruffle is open source. Placards are generated ahead of time with a local model on the RTX 3070 and shipped as static files; optional live placards use Chrome's built-in AI on the visitor's machine. No paid APIs.

## Already-built check

Searched the web, GitHub and npm. The Wayback Machine itself shows single snapshots but leaves broken assets and dead links as they are; OldWeb.today (Webrecorder) runs emulated old browsers against archives but does no repair or curation and is niche; nazroll/wayback-site-recovery on GitHub is a small agent skill for recovering one dead site for its owner; DomRecovery and Wayback Machine Downloader are paid site-restoration services. None offers a surfable, repaired, curated museum. npm name `web-rewind` is free.
