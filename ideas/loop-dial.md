---
status: found
found: 2026-12-25
title: loop dial
pitch: A local-first reasoning-depth studio for NVIDIA's new Dory2.0 4B looped transformer where you race 1, 2, 3 and 4 recurrent layer passes side by side on your own documents and puzzles, watching extra loops flip wrong answers right in real time.
demo: Drop a dense lab report or tricky contract clause into loop dial, hit Race to watch 1-loop, 2-loop, 3-loop and 4-loop runs stream side by side on a local RTX 3070, see 1-loop miss the detail while 2-loop and 3-loop flip red to green with a live verdict-diff highlight, and export an auto-routing profile that saves 3x latency on easy prompts.
sources:
  - https://research.nvidia.com/labs/nemotron/dory2.0/  # posted 2026-12-22
  - https://x.com/MaziyarPanahi/status/2136518082898378991  # posted 2026-12-25
  - https://x.com/itsjdraven/status/2136327276363161819  # posted 2026-12-25
---

NVIDIA just released Dory2.0 4B, an open-weight looped language model whose middle 24 layers can run one to four times per request—turning one tiny 4B checkpoint into four distinct compute budgets without changing weights. Early testers immediately noticed concrete moments where 1 loop misses a buried fact in a chart or document and 2 loops nails it, making recurrent depth a first-class user control rather than a hidden research parameter.

## Rough scope

1. **Four-lane loop racer.** Run any prompt or attached document (PDF, CSV, Markdown, code snippet) across 1, 2, 3 and 4 recurrent loops through a local `llama.cpp`/GGUF bridge, streaming tokens, wall-clock latency and tokens/sec side by side.
2. **Interactive Think Loops dial and diff lens.** Scrub a physical-feeling 1×–4× depth dial to compare outputs cleanly, highlighting the exact sentences, numbers or citations that changed or flipped when extra loops were added.
3. **Token certainty and compute budget charts.** Plot per-token log-probability heatmaps alongside an accuracy-vs-latency curve so you can see exactly where deeper loops stop paying off on your own test set.
4. **Prompt suite benchmark runner.** Load a small CSV/JSON of personal evals (invoice checks, SQL queries, regexes, clinical/financial extractions) and build a visual matrix showing the minimum loop depth that passes each case.
5. **Local auto-router export.** Generate a lightweight local proxy config that routes simple queries to 1 loop and automatically escalates low-confidence responses to 3 or 4 loops.

## Fit

Strong fit for Jack's real-time React/TypeScript UIs, AI tooling and local RTX 3070 workflow, turning a brand-new architecture milestone into a crisp, legible visual workbench that demos brilliantly in under a minute.

## How it runs free

React/TypeScript frontend hosted on Vercel's free tier (or run locally) talking to a free local `llama.cpp` server running the open-weight `NVIDIA-Nemotron-Labs-Dory2.0-4B` GGUF checkpoint on Jack's RTX 3070 PC (8.2 GB BF16, ~2.5–4.5 GB in Q4/Q8). Zero cloud APIs or per-token costs.

## Already-built check

Searched the web, GitHub and npm. `ggml-org/llama.cpp` PR #32766 and Hugging Face model cards provide raw inference weights and CLI flags; general local chat apps like Ollama WebUI and LM Studio have no side-by-side recurrent loop racer, verdict-flip diffing or loop-depth auto-router. npm name `loop-dial` is free.
