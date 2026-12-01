---
status: building
found: 2026-12-01
title: yes-chef
pitch: A Mac Electron control room for the-beef. Every prompt becomes an order that yes-chef routes to the right agent (Claude Code, Codex, Grok Build or a local model) and the right Pancake Stack workflow, then logs. Agents can hand orders to each other, review each other's work, and race on the same fix, and the-beef is the one memory they all share.
demo: Type "fix the hook in elvis" with no tag and watch yes-chef route it to Claude with the pancake fix workflow, open a tab, and start in the-beef; when Claude finishes, Codex reviews the change in a second tab; mid-task Claude asks Grok through yes-chef's MCP tool what X is saying about a release, and the answer comes back; the order log shows all three runs; the idea queue board shows yes-chef's own idea moving to "picked".
sources:
  - https://www.tolsai.com/tools/dash-canvas-run-claude-code-codex-cursor-side-by-side  # posted 2026-11-29
  - https://www.technology.org/2026/12/01/cursor-renamed-grok-build-spacexsi-agents-window-build-december-7/  # posted 2026-12-01
  - https://dev.to/apoorvdarshan/how-i-hand-one-conversation-between-claude-code-codex-and-four-other-coding-agents-8mn  # posted about 2026-11-02
  - https://agentsroom.dev/features/multi-provider  # seen 2026-12-01, about 19 days old
---

## What it is

Jack's subscriptions are Claude, ChatGPT (Codex), Grok (Grok Build, which is Cursor renamed) and a local model, and each lives in its own app. The-beef already decides where work goes (project map, wiki, steering, idea queue), and Pancake Stack already decides how it is done. yes-chef is the program that reads both, starts the right agent, and keeps a record. The Electron window is one view of it.

The name comes from The Bear, the show the-beef is named after: Jack calls the order, and every agent answers "yes, chef" from its station.

## The order

Every prompt becomes an order: the request, the project, the Pancake workflow, the agent, and what happened. Everything else is built around orders.

1. Intake: one prompt bar in the app, or a `beef` command in a terminal.
2. Decide: a pure function from the prompt, the project map, the routing rules, past orders, quota state and the time to a plan such as `{project: elvis, workflow: fix, agent: claude, reviewer: codex}`. Fixture prompts test it.
3. Run: one adapter per vendor starts that vendor's own program with the Pancake command (`/pancake-stack:pancake` for Claude Code, `$pancake-stack:pancake` for Codex, `/pancake` for Grok Build).
4. Record: each order is logged with project, revision, workflow, agent, duration, outcome and whether Jack overrode the choice.
5. Learn: Pancake's `reflect` reads the log and proposes routing changes. Jack approves them, and they land in the-beef.

## Where agents start

Every agent starts inside the-beef, and the order names the project. The agent follows the "Enter a project" steps in the-beef's AGENTS.md: it reads the project's wiki page and the project's own instructions before acting, and runs commands from the project's checkout. Claude Code is started with the project's checkout added as a working directory (`--add-dir`), and the other adapters use their own equivalent. A project's instructions do not load automatically from the-beef, so reading them is a step the agent has to take.

## Who owns what

| Decision | Owner |
| --- | --- |
| Where projects live, machine facts | the-beef project map and wiki, read as they are |
| Routing rules | a new steering file in the-beef, agreed with Jack on 2026-12-01 |
| Which workflow and how carefully | Pancake Stack, never reimplemented |
| How to start each vendor's program | yes-chef's adapters |
| The order log and the router | yes-chef's own repository |
| Whether routing is good | routing fixtures in Pancake Stack Evals |

## Phases

1. `beef` command, no UI: read the project map, start the named agent in the-beef for that project with the Pancake command, log the order. Check: one order each for Claude Code, Codex and Grok Build reaches the right project.
2. Electron app: orders as tabs, chat tabs for chatgpt.com, grok.com and claude.ai in persistent sessions, and a view of the-beef as shared memory. Check: every tab signs in and answers.
3. Cross-vendor review: one vendor writes, another runs Pancake `check`, a third can run `challenge`. Check: a change written by Claude gets a Codex review in the order log.
4. Automatic routing: with no tag, the local model and the routing rules pick the agent, and the app shows the choice before sending. Check: the routing fixtures pass in Pancake Stack Evals.
5. MCP server: agents hand orders to each other with `beef.dispatch`, still through each vendor's own program. Check: Claude gets a Grok answer back mid-task.
6. Bake-offs and learned routing: the same order runs on several agents in separate worktrees, Pancake `check` judges, and wins per workflow and project feed routing proposals. Orders route around a subscription that is near its limit. Check: a bake-off keeps one result and records the others.
7. The-beef's own processes: the idea queue as a board (picking an idea starts the queue build), stale "Checked on" dates in the wiki, project checkouts missing or dirty, and Showcase statuses. Check: the board matches `ideas/`.

## Rules it has to keep

- Every agent runs as its vendor's own program, signed in to Jack's own account. Anthropic bars subscription logins in third-party tools and in the Agent SDK ([The Register, 6 April 2026](https://www.theregister.com/2026/04/06/anthropic_closes_door_on_subscription/)), so yes-chef never reads a login token or calls a vendor's API itself.
- The vendors' chat memory stays in their own tabs. The-beef is the shared memory.
- Unattended orders (bake-offs, the queue build) each run in their own worktree with the narrowest permissions that work.
- Cross-vendor review and bake-offs spend two or three times the usage, so they are opt-in per order until the log shows they are worth it.

## Design reference

The look follows Grok Bot, the Mac and iPhone app SpaceXAI and Cursor launched in August 2026 ([9to5Mac, 21 August 2026](https://9to5mac.com/2026/08/21/grok-bot-is-an-all-new-iphone-and-mac-app-from-spacexai-and-cursor/)): its level of polish and its layout ideas, not a copy of its look.

## Styling

shadcn/ui on Tailwind 4 and Radix, the same stack as Panky's web app and agentcanuse (both on `shadcn` 4.23, `radix-ui` 1.8.1 and Tailwind 4.3.5 on 2026-12-01).

- One dark token file of CSS variables for colour, radius, spacing and type, written before the first component. A lint rule fails on arbitrary Tailwind values such as `bg-[#111]`.
- The xterm.js theme for the agent tabs is generated from the same tokens, so terminals and the app chrome stay in step.
- Command, Tabs, Resizable, Sheet, Tooltip and Sonner cover the prompt bar, the order tabs and the panes.
- Grok Build's desktop app sets the polish level: dense dark surfaces, quiet borders, one accent. Borrow those ideas, not its look.
- Before building, mock two or three dark palettes as screenshots for Jack to pick from.
- If Jack's planned replacement for Pancake UI exists by then, yes-chef can move onto it. It does not wait for it.

## Unknowns to settle first

- Google sign-in often refuses embedded browsers, so the chat tabs may need email login.
- Whether Grok Build can search X the way the Grok app does decides whether X research goes to the agent or the grok.com tab.
- Reports say Anthropic paused moving scripted `claude -p` use to a separate credit pool on 15 June 2026. Check Anthropic's own pages before phase 1.
- Grok Build is Cursor renamed, and Pancake Stack is already set up for Cursor on the Mac, so it should work there. The rename takes effect on 7 December 2026, so confirm the command and plugin folder after that date.
- The shared MCP list overlaps with the mcp-once idea. Build one and reuse it in the other.

## Already-built check

Checked the web on 1 December 2026. Many apps run several coding agents side by side: T3 Code, Traycer, Cockpit, Conductor, DASH, AgentsRoom, and Coincide, which hands one conversation between agents. Zed runs them through the Agent Client Protocol. Harness Router picks an agent per request, as an MCP server. None found routes through a personal home repository and a shared workflow library, sends work across vendors for review, or keeps a log that improves the routing.
