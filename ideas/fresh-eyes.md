---
status: found
found: 2026-12-11
title: fresh eyes
pitch: Drop in your notes app export and an on-device AI reads every single note, leaves a margin comment on each one, digs up the plans you forgot and the ideas you keep rewriting, and turns it into a story about what your notes say about you, with nothing leaving your browser.
demo: Drag in an export of 600 Apple Notes, watch margin comments fill in note by note in real time, jump to a "you wrote this idea five times since 2021" thread and a pile of unfinished lists, then flick through a shareable highlights story that shows no private text.
sources:
  - https://x.com/Life_is_reas0n/status/2130434281914900827  # posted 2026-12-08
---

## Why

Someone said they would pay for a person to go through their notes app and tell them their thoughts on every note. The post got a couple of hundred likes. Most people have years of notes they never reread. Existing AI note tools let you search or chat with your notes, but none of them reads every note and gives a view on it.

## Rough scope

1. **Import.** It reads Apple Notes exports (HTML or Markdown from the free Exporter app), Google Keep from Google Takeout, Obsidian or any Markdown folder, and plain text. It parses everything in the browser into a local IndexedDB store, keeping dates and folders.
2. **Read every note.** A queue runs each note through an on-device model with a WebWorker, live progress and resume. It produces a margin comment, a type (idea, plan, list, journal, reference), open loops ("you never booked this") and a short embedding.
3. **Across the whole archive.** It clusters embeddings to find recurring ideas over the years, duplicates and near-duplicates, abandoned lists, and promises with dates that have passed. Each cluster gets a short take.
4. **Reader UI (React).** It shows a two-pane notebook with comments in the margin, filters ("unfinished", "recurring", "good ideas you dropped") and a timeline of what you thought about by month.
5. **Shareable story.** A Wrapped-style card deck (themes, note personality, "longest-running idea") is generated only from aggregate labels, never raw note text. It exports as images or as a static page on Vercel.

## Fit

It uses browser AI and browser performance: a long local inference queue, embeddings and virtualised lists over thousands of notes. It's a React UI with a strong privacy angle that's easy to show and share.

## How it runs free

Inference runs in the browser. It uses Chrome's built-in Prompt API (Gemini Nano) where it's available, or WebLLM or Transformers.js on WebGPU with a small open model (such as a Qwen or Gemma small variant) otherwise. Embeddings come from a Transformers.js MiniLM model. An optional "fast mode" points at Ollama on Jack's RTX 3070 PC. There's no backend, and the app and share pages are static files on free Vercel hosting.

## Already-built check (2026-12-11)

I searched the web, GitHub and npm. Notes2ai, ChatNotes and NotesChatAI are small Mac apps for AI search, chat or weekly summaries over Apple Notes. Prismo and Capsule organise new notes as you write them. Apple Intelligence and Notion AI summarise one note at a time when you ask. None reads the whole back catalogue and comments on every note, and none works across Keep, Obsidian and Apple Notes in the browser. The npm name `fresh-eyes` is free.
