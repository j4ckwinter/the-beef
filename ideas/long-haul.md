---
status: found
found: 2026-12-30
title: long haul
pitch: A 30-day reality show for local coding models, where December's open-weight models each maintain their own copy of the same app with a new feature request, bug report or changed requirement every day and never get a reset, and a public site shows which codebase rots.
demo: The site's timeline scrubs through 30 days as three model lanes race, with live charts for tests passing, regressions, lines of code and complexity, a day-by-day diff viewer, and a side-by-side of each model's app on day 1 and day 30, ending on the leaderboard.
sources:
  - https://x.com/sonuv_dev/status/2136271170165211208  # posted 2026-12-25
  - https://x.com/alexlberin/status/2137590921504215147  # posted 2026-12-28
---

Someone wished for a coding benchmark that runs for 30 days, where each model keeps maintaining its own copy of one app with no resets, so you see who piles up debt. December brought a wave of open-weight 30B-class coding models (Meta's Muse Glimmer 1.5, Qwen4, Nemotron Cascade 3), with posts saying Glimmer runs in about 8 GB of VRAM. That makes it possible to run the whole thing on Jack's own PC instead of paying for frontier APIs.

## Rough scope

1. Seed app and change script: a small but real TypeScript app (for example a React plus Node todo or booking app) with a hidden acceptance test suite, and a scripted 30-day queue of feature requests, bug reports and requirement reversals written as issues.
2. Harness: each night, for each model, check out that model's own branch, give the agent the day's issue and its repo, and let it work with a fixed time and token budget through Ollama or llama.cpp. Run the hidden tests plus all earlier days' tests to catch regressions.
3. Metrics: pass rate, regressions, lines of code, cyclomatic complexity, dependency count, bundle size, lint errors and time taken, saved as JSON per day.
4. Public site: a Next.js site with a timeline scrubber, per-model lanes, a diff viewer for any day, embedded live previews of each model's app at any day, and a leaderboard. Each day publishes as a static build.
5. Seasons: rerun with new models as they come out, and let people propose the next season's app and change script by pull request.

## Fit

Same spirit as agentcanuse (a nightly public test with a leaderboard) but about coding models rather than browser engines, so no overlap. It's AI and dev tools with a strong React and data-viz front end, and it shows off the 3070 inference box.

## How it runs free

Models run locally on Jack's RTX 3070 PC via Ollama or llama.cpp, one model at a time overnight (quantised 30B-class models, with CPU offload where needed). The site is static and hosted on Vercel's free tier, with results committed to the repo. No paid APIs. If a model needs more VRAM than the 3070 has, it's left out of the season rather than paid for.

## Already-built check

Checked web, npm and GitHub on 2026-12-30. Research benchmarks already exist: Alibaba's SWE-CI (233 days of maintenance on 100 codebases), SWE-Milestone, and GoodCodeBench's maintainability scoring. They're papers with tables, not a watchable, browsable season you can scrub through, and none focus on models you can run at home. aura-maintainer on GitHub is a single-agent demo. The npm name `long-haul` is free.
