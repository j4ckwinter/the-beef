---
status: found
found: 2026-12-01
title: over-to-you
pitch: A Mac Electron app that puts every AI subscription in one window, with Claude Code, Codex, Cursor/Grok Build and a local model in terminal tabs and ChatGPT, Grok and Claude chat in web tabs. One prompt bar picks the agent and folder for each prompt, and one settings page shares MCP servers and project memory with every agent.
demo: Type "@claude ~/dev/elvis fix the hook" in the prompt bar and watch a Claude Code tab open in that folder and start work; type a research prompt with no tag and watch the local model suggest Grok, then the Grok tab opens with the prompt ready; add one MCP server on the settings page and show all four coding agents listing it.
sources:
  - https://www.tolsai.com/tools/dash-canvas-run-claude-code-codex-cursor-side-by-side  # posted 2026-11-29
  - https://www.technology.org/2026/12/01/cursor-renamed-grok-build-spacexsi-agents-window-build-december-7/  # posted 2026-12-01
  - https://dev.to/apoorvdarshan/how-i-hand-one-conversation-between-claude-code-codex-and-four-other-coding-agents-8mn  # posted about 2026-11-02
  - https://agentsroom.dev/features/multi-provider  # seen 2026-12-01, about 19 days old
---

## What it is

Jack pays for Claude, Cursor, Grok and ChatGPT and runs a local model, and each lives in its own app: iTerm for Claude Code, the ChatGPT website, the Codex extension in VS Code, Grok Bot and the Cursor app. over-to-you is one window for all of them. A prompt says which agent and which folder it is for, by tag at first and by a local-model guess later, and the app hands it over.

## Rough scope

1. Shell: a Mac Electron window with a sidebar. Agent tabs are terminal panes (node-pty and xterm.js) that run the vendors' own programs: `claude`, `codex`, Cursor's `agent` or Grok Build's `grok`, and Ollama. Chat tabs embed chatgpt.com, grok.com and claude.ai, each in its own persistent session, so the vendors' memory keeps working. Check: every tab signs in and answers.
2. Prompt bar: `@agent <folder> <prompt>` starts that agent in that folder with the prompt. Check: each agent starts in the right folder.
3. Routing: with no tag, the local model suggests an agent and folder, and the app shows its choice before sending. Research prompts open the matching chat tab with the prompt on the clipboard rather than typing into the site. Check: ten sample prompts land where Jack would have sent them.
4. Shared setup: one list of MCP servers and one memory file, written into each agent's config with that agent's own commands so nothing else in the config is overwritten. Check: one server added in the app shows up in every coding agent. This overlaps with the mcp-once idea, so build one and reuse it in the other.

## Rules it has to keep

- Claude runs only as the real `claude` program signed in with Jack's own account. Anthropic bars subscription logins in third-party tools and in the Agent SDK ([The Register, 6 April 2026](https://www.theregister.com/2026/04/06/anthropic_closes_door_on_subscription/)), so the app never reads Claude's login token or calls Anthropic itself. The other vendors are handled the same way for consistency.
- The app never merges or scrapes the vendors' chat memory. It stays in their own tabs.

## Design reference

Jack wants the look of Grok Bot, the Mac and iPhone app SpaceXAI and Cursor launched in August 2026 ([9to5Mac, 21 August 2026](https://9to5mac.com/2026/08/21/grok-bot-is-an-all-new-iphone-and-mac-app-from-spacexai-and-cursor/)). Take its level of polish and its layout ideas, not a copy of its look.

## Unknowns to settle first

- Google sign-in often refuses embedded browsers. If Jack signs in to ChatGPT or Claude with Google, those tabs may need email login.
- Cursor is being renamed Grok Build, with the change taking effect on 7 December 2026. Cursor and Grok may become one subscription and one agent tab.
- Whether Grok Build can search X the way the Grok app does decides whether X research goes to the agent tab or the chat tab.

## Already-built check

Checked the web on 1 December 2026. Many apps run several coding agents side by side: T3 Code, Traycer, Cockpit, Conductor, DASH, AgentsRoom, and Coincide, which hands one conversation between agents. Zed runs them through the Agent Client Protocol. Harness Router picks an agent per request, but as an MCP server, not inside an app where you can see the agents. None found pairs automatic routing with chat tabs that keep the vendors' memory, plus one shared MCP list and memory file.
