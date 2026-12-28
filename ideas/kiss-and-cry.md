---
status: found
found: 2026-12-28
title: kiss and cry
pitch: Letterboxd for figure skating, where fans log the programs they've watched, rate and review them, keep a diary and lists, and get a season-in-review card, with every program page built from public competition results.
demo: Search a skater, open their Olympic free skate page with music, scores and element breakdown, log it with four and a half stars and a short review, add it to a "best free skates of the quad" list, then open the profile diary and a shareable season-in-review card.
sources:
  - https://x.com/ILIAG0LD/status/2135920749995045140  # posted 2026-12-24
---

A skating fan asked for a Letterboxd-style app for figure skating, somewhere to log the programs they have watched. Film, TV, games and F1 fans all have their logging apps; skating fans keep notes in their heads or spreadsheets, even though the sport is built around discrete, rewatchable performances with music, choreography and scores.

## Rough scope

1. **Program catalog.** Import events, segments and programs (skater, season, segment, music, total and component scores) from public competition results into Postgres, with a repeatable import script.
2. **Program and skater pages.** Score and element breakdowns, links out to official or broadcaster video where it exists, and a skater page with every season's programs.
3. **Logging.** Mark watched, rate in half stars, write reviews with spoiler tags, like and rewatch, with an activity feed.
4. **Diary, lists and follows.** Profile diary, ranked lists, following other fans and seeing what they logged.
5. **Season in review.** A generated, shareable card and page with favourite programs, most-watched skaters and rating stats, plus Open Graph images for links.
6. **Polish and demo.** Search, mobile layout, seed data from the current season and a recorded demo.

## Fit

A full-stack React and Next.js product for a passionate, social fandom, with real-time feeds, search and shareable images. It is ambitious and shareable rather than another CLI, and it demos well as a logging flow.

## How it runs free

Next.js on Vercel's free tier, with auth and Postgres on Supabase's free tier. Results come from public competition results that are already published openly; videos are links out, never rehosted. Share images use Vercel's free Open Graph image generation. No paid APIs.

## Already-built check

Searched the web, app stores, GitHub and npm. SkatingScores and Skater Stats are results and statistics sites (Skater Stats adds a practice log and program planner for skaters), and IceStudio, SkateTwin and IceNote are practice logs for skaters, not fan diaries. One skating results account has started letting fans rate segments (https://x.com/rockerskating/status/2133230530090910156), but nothing widely adopted gives fans a full Letterboxd-style diary, reviews, lists and social feed for programs. npm name `kiss-and-cry` is free.
