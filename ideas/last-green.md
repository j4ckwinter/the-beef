---
status: found
found: 2026-12-28
title: last green
pitch: A time machine for home and work automations that snapshots every n8n, Node-RED and Home Assistant workflow, lines each version up against its run history, and answers "what changed since it last worked" with a visual graph diff and one-click restore.
demo: An n8n workflow's runs turn red on the timeline; click "since last green" and the node graph lights up the one HTTP node whose header was tweaked yesterday, with before and after side by side and a one-line summary; hit restore, trigger it again, and the timeline goes green.
sources:
  - https://x.com/boringdev77/status/2135586243056476620  # posted 2026-12-23
  - https://x.com/josesilesIA/status/2135677708608643224  # posted 2026-12-23
---

People who run automations keep hitting the same wall: a workflow that ran fine last week starts failing, and the only way to find out why is clicking through every node trying to remember what they touched. One builder asked outright for a "what changed since it last worked" button, and a reply called a git diff for automations an instant install, because the culprit is always a small tweak that seemed harmless.

## Rough scope

1. **Local snapshot agent.** An `npx last-green` Node agent that runs next to the user's automation tool, polls its own local API with the user's own key (n8n's public API first), stores every workflow version in SQLite, and pulls execution results so each version knows whether its runs passed or failed.
2. **Semantic diff engine.** Compare two workflow versions as graphs, not JSON: nodes added, removed, renamed, rewired or reconfigured, with layout-only moves ignored and credentials redacted.
3. **Timeline and graph view.** A React app with a run timeline coloured by outcome and a React Flow graph that highlights changed nodes, with a parameter-level before/after panel and a "since last green" jump that picks the last passing version and the first failing one.
4. **Restore and bisect.** One-click restore of any version through the tool's API, plus a bisect mode that walks the versions between green and red.
5. **More platforms.** Adapters for Node-RED flows (admin API) and Home Assistant automations (REST/WebSocket API), so one timeline covers all of them.
6. **Plain-English summaries and demo.** Optional change summaries from a small local model through Ollama, then a recorded demo.

## Fit

Developer tooling with a real-time, visual React UI: graph rendering, live timelines and a Node agent, all in TypeScript. It shows well in a 30-60 second recording because the answer is a highlighted node on a graph.

## How it runs free

Everything runs on the user's own machine: the Node agent, SQLite storage and the React UI it serves locally (a static demo build can sit on Vercel's free tier). It only talks to the user's own n8n, Node-RED or Home Assistant instance through their own APIs. Summaries are optional and use a local Ollama model, such as one on Jack's RTX 3070 PC. No paid APIs.

## Already-built check

Searched the web, GitHub and npm. n8n's own workflow diffs only compare against a connected Git repository (a source-control feature), and its built-in workflow history keeps 24 hours on the free tier, with neither tied to run outcomes. Small community tools exist: the llmx.tech n8n workflow diff page, Keel (a diff page plus a snapshot-and-alert agent in progress), and GitHub repos such as `zzgtylor/n8n-xray`, `jdestep93/n8n-node-delta` and `Automations-Project/n8n-workflows-comparator` with a handful of stars. None is widely adopted, none links versions to the last passing run, and none covers Node-RED or Home Assistant. A Claude skill for Home Assistant automation diffs exists but is a text-only agent skill. npm name `last-green` is free (`lastgreen` is taken).
