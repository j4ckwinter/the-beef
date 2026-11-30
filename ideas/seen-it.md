---
status: found
found: 2026-11-30
title: seen-it
pitch: A local dashboard that indexes every Playwright run video with Mistral's new open Clipstral model, so you can type what went wrong ("the cookie banner covers the pay button") and the runs where it happened rank first, opened at the right second.
demo: Open a grid of 100 recorded checkout runs from a flaky suite; type "spinner never goes away" and watch the grid reorder live with the three bad runs on top; click one and the player jumps to the moment the spinner stalls; type a second sentence and see the runs cluster into "passed", "stuck spinner" and "banner over button"; export the matching moments as one shareable supercut GIF.
sources:
  - https://mistral.ai/news/mistral-multimodal-embed/  # posted 2026-11-30
  - https://x.com/ReindentAI/status/2127429647327445145  # posted 2026-11-30
---

## What it is

Mistral released Clipstral (Mistral Multimodal Embed) today: a 1.2B open-weight model that puts images, short video clips and text in one embedding space. Their own example is a robot repeating a task 100 times, where you describe the failure and the failed run ranks first. End-to-end test suites have the same shape. Playwright and Cypress already record a video of every run, but nobody watches 100 videos to find the flaky one. seen-it makes those recordings searchable by describing what you saw.

## Rough scope

1. Ingest: a CLI and Playwright reporter that collects run videos, test titles and pass/fail from a local results folder or a downloaded CI artifact, then cuts each video into 16-frame clips.
2. Index: a local worker that embeds clips with Clipstral on the GPU (CPU fallback) and stores vectors in a local SQLite/vector file, incrementally, so new runs are added in seconds.
3. Search UI: a React dashboard with a live-reordering run grid, a timeline heatmap of where each query matches, and a player that jumps to the best clip.
4. Cluster and compare: group runs by which saved queries they match, and diff two branches or releases ("this moment appears in 9 runs on main and 0 on last week's tag").
5. Share: export the matched moments as a supercut GIF or MP4 and a static HTML report that can be dropped in a PR or hosted on Vercel.

## Fit

Real-time React UI, Node tooling around Playwright, browser testing and local AI. It sits next to same-again (which replays and diffs screenshots) without overlapping: same-again pins a run to compare builds, seen-it searches the videos of runs that already happened.

## How it runs free

Clipstral weights and inference code are Apache 2.0 on Hugging Face. At 1.2B parameters it should fit comfortably on the RTX 3070's 8 GB in half precision, with a slower CPU path for laptops. Playwright records videos for free. Everything runs locally; the optional shared report is a static page on Vercel's free tier. No paid API, account or key.

## Already-built check

Checked web, npm and GitHub on 30 Nov 2026. Cairntrace and Piwi for Playwright offer semantic search and clustering over failure logs and traces, not over what the video shows. Local video moment search exists in small open-source projects (VidXP, SIFT-Video, Amon Hen, Clip-It) aimed at personal libraries, and Apple Photos searches moments in phone videos, but none of them read test runs, pass/fail or branches. The npm name `seen-it` is unclaimed (`flakescope` and `sawit` are taken).
