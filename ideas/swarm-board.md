---
status: found
found: 2026-12-21
title: swarm board
pitch: A local-first visual decision and critique room powered by Hugging Face's new SmolSwarm-9B, where a team of local agents claims sub-questions on a live shared board, challenges each other's claims with inline citations to your document, and converges on a verdict card.
demo: Drop a real system-design RFC or tricky contract into swarm board, hit Run Swarm, watch four local SmolSwarm-9B agents spin up on a spatial message board, pin conflicting edge cases and challenge each other's notes in real time with clickable line citations back to the document, then export the final cited verdict card as a clean shareable summary.
sources:
  - https://x.com/ben_burtenshaw/status/2133593698151923881  # posted 2026-12-17
  - https://x.com/lvwerra/status/2133952654485454998  # posted 2026-12-18
---

Hugging Face just released SmolSwarm-9B, an open-weight 9B model trained specifically to collaborate as a team of agents over a shared message board rather than working solo. Right now the release only ships training recipes and a terminal Pi extension, so everyday engineers, founders and readers have no visual way to throw a real document or hard trade-off at a local swarm and watch it argue its way to a sharper answer.

## Rough scope

1. **Local SmolSwarm runner.** Connect to a local Ollama or llama.cpp server running a 4-bit quantized SmolSwarm-9B (comfortably fits on Jack's RTX 3070 8 GB PC or an Apple Silicon MacBook), implementing the model's shared message-board turn protocol with streaming tokens and pause/steer controls.
2. **Spatial message-board canvas.** A real-time React board showing each agent's role (e.g. Skeptic, Edge-Case Hunter, User Advocate, Pragmatist), active claims, rebuttals and resolved threads, with live edges showing which note challenged or verified which.
3. **Document grounding and inline citations.** Drop in Markdown, a PR diff, a PDF or plain text; every agent note links directly to highlighted passages in a split-pane document viewer so you can verify claims in one click.
4. **Sandboxed scratchpad checks.** Let agents run quick in-browser JS/Pyodide calculations or unit assertions to verify numbers, timelines or logic before posting a conclusion to the board.
5. **Verdict card and replay.** Collapse the finished debate into a clean, structured decision brief (agreements, unresolved risks, top questions to answer) exportable as Markdown or a self-contained HTML replay link.

## Fit

Real-time streaming React UI, spatial canvas craft, local AI tooling that makes direct use of Jack's RTX 3070 inference box, and riding a brand-new Hugging Face open-weights release from this week.

## How it runs free

React/Vite frontend hosted on Vercel's free tier (or run locally alongside the model) talking to a local Ollama / llama.cpp endpoint serving the open-weight SmolSwarm-9B model on Jack's RTX 3070 PC or MacBook. Optional calculations run in-browser via Web Workers / Pyodide. Zero paid APIs, zero cloud GPU bills, zero data leaving the machine.

## Already-built check

Searched the web, GitHub and npm. `huggingface/smol-swarm` ships training recipes and a CLI Pi extension; `Vesperino/swarm-board` is a small Claude Code tool; `SlopCommunistCooperative/gemini-swarm-board` has 4 stars and targets cloud Gemini; CrewAI and AutoGen are developer Python frameworks rather than an end-user visual critique room for SmolSwarm-9B. Nothing widely adopted offers a local visual message-board studio for SmolSwarm-9B. npm name `swarm-board` is free.
