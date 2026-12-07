---
status: found
found: 2026-12-07
title: what's the plan
pitch: Drop in a group chat export and get the board the group never pinned, with every plan, time, place, rota and open question pulled out on-device, kept right as plans change, and shareable as one link.
demo: Drag a 6,000-message WhatsApp export from a volunteer group onto the page; cards stream onto a board as the on-device model reads it ("Saturday setup, 8:30am, church hall"); one card flips to "moved to 9am" with both messages linked; click a card to jump to the exact messages in a chat view; filter to "asked of me"; export next month as an .ics and copy a share link that opens the read-only board in a second window.
sources:
  - https://x.com/i/status/2128422921903190360  # posted 2026-12-03
---

## The itch

Someone in a church volunteer group chat wished the group would just pin the schedule, because finding Saturday's setup time meant scrolling through everything (link above). Every busy group chat has the same problem: the plan is in there somewhere, changed twice, buried under 400 messages.

## Rough scope (about a week of agent work)

1. Importers: WhatsApp (iOS and Android export formats, several date locales, zip or txt), Telegram JSON, Discord (DiscordChatExporter JSON) and Slack exports, normalised into one message stream in a Web Worker. A virtualised chat view stays smooth at 50k+ messages.
2. Extraction: chunk by day and reply thread, then run Chrome's built-in Prompt API (Gemini Nano) with JSON Schema constrained output to pull out events, decisions, tasks and rota assignments, open questions and important links. Every item cites the message ids it came from. A settings switch points it at a local Ollama model instead.
3. Merge: follow an item across messages so a time change, venue swap or cancellation updates one card instead of making three; dedupe; flag low-confidence items as "check this".
4. Board UI: timeline plus columns (Upcoming, Decided, Open questions, Who's doing what), jump-to-source, and a "mentions me" filter by name.
5. Out: .ics export, a share link with the board compressed into the URL fragment (no server), and a PNG card. Re-importing a newer export only processes the new messages.
6. A synthetic sample chat export for the demo (no real people's messages), the recording, and a README.

## Fit

React, Web Workers, big-list rendering performance and on-device AI: squarely Jack's frontend and browser-performance work, and a non-developer can use it.

## How it runs free

A static app on Vercel's free tier. Parsing happens in the browser and extraction uses Chrome's built-in Gemini Nano on the device, which costs nothing; the optional fallback is a local model on Jack's RTX 3070 through Ollama. Share links carry the board in the URL fragment, so there is no database, and the chat never leaves the device.

## Already-built check (7 Dec 2026)

Searched the web, npm and GitHub. Small tools cover a slice: WpCalendar (wpcalendar.vercel.app) and Smart Calendars' chat-to-calendar turn chats into calendar events, and GitHub projects TL-DR, noticecatcher and Deadline-Extractor pull deadlines out into .ics files. None is widely adopted, and they stop at a calendar file: no living board that tracks changes, cites the messages, covers tasks and open questions, or shares as a link. WhatsApp's own group events need someone to create them by hand. The npm name `whats-the-plan` is free.
