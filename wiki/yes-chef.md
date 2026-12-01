# yes-chef on this Mac

yes-chef is one window for every AI agent Jack pays for. An order typed into it is routed by this repository's project map and [routing rules](../steering/routing.md) to Claude Code, Codex, Grok Build or a local model in a terminal tab, or to ChatGPT, Grok or Claude in a chat tab. Agents start inside this repository with the project's checkout added and Pancake Stack in front of the request. It also has a `beef` command and an MCP `dispatch` tool so agents can hand work to each other. Jack asked for it to be built directly on 1 December 2026, from the idea queue's yes-chef idea, rather than in a queue build. Its checkout is `../yes-chef`, relative to this repository's root. This page describes the Mac.

The project owns its own facts. Read its [contributor instructions](../../yes-chef/AGENTS.md) and [README](../../yes-chef/README.md).

## How it touches this repository

Checked on 1 December 2026 against yes-chef's `main`.

- It reads `AGENTS.md` for the project map, `steering/routing.md` for routing rules and `ideas/` for the idea queue board. It writes nothing here.
- Its order log lives in `~/Library/Application Support/yes-chef/orders.jsonl`, not in this repository, because this repository keeps no task history.
- Every agent it starts has this repository as its working directory. A change to the project map's table shape, the routing table's columns, or the idea frontmatter changes what yes-chef reads; its tests carry a copy of each shape.
- `YES_CHEF_BEEF` points it at another checkout of this repository. Its scripts use a scratch `YES_CHEF_DATA` so trial orders stay out of Jack's log.

## The state of the checkout

Checked on 1 December 2026.

- It is on `main`, pushed to the private repository [j4ckwinter/yes-chef](https://github.com/j4ckwinter/yes-chef), created at Jack's request on 1 December 2026.
- Not packaged: run it with `npm run dev` from the checkout. It has not been installed into `/Applications`.
- `~/.local/bin/beef` links to `bin/beef.mjs` in the checkout, so `beef` on the `PATH` runs whatever the checkout holds.
- The MCP `dispatch` tool is not registered with Claude Code: adding it from a session was blocked by the permission check, as with mezzala. Jack can add it with `claude mcp add --scope user yes-chef -- node ~/dev/yes-chef/bin/beef.mjs --mcp`. A handshake against `beef --mcp` listed the `dispatch` tool.
- Installed agents: `claude` (Claude Code 2.1.333) and `codex` (0.166.0). Cursor's or Grok Build's command line is not installed, so the Grok station shows as unavailable, and its `grok` command and flags are untested. Ollama 0.40.13 is installed but was not running, so model-suggested routing has only been tested against a stand-in.
- One real order ran through the app on 1 December 2026: a read-only Claude Code question about elvis, recorded in the demo. Claude asked to trust `../elvis` for that session first, and the demo script answered yes.
- The chat tabs load chatgpt.com in its own persistent session. Signing in has not been tried.
- Jack chose the warm `ember` palette on 1 December 2026; the neutral and blue alternatives were removed.

## Showcase

- Idea sources: [DASH](https://www.tolsai.com/tools/dash-canvas-run-claude-code-codex-cursor-side-by-side) (posted 29 November 2026), [Cursor renamed Grok Build](https://www.technology.org/2026/12/01/cursor-renamed-grok-build-spacexsi-agents-window-build-december-7/) (posted 1 December 2026), [handing one conversation between agents](https://dev.to/apoorvdarshan/how-i-hand-one-conversation-between-claude-code-codex-and-four-other-coding-agents-8mn) (about 2 November 2026), [AgentsRoom](https://agentsroom.dev/features/multi-provider) (seen 1 December 2026).
- Demo: `../yes-chef/docs/demo.gif`, about 20 seconds, at the top of the README. `scripts/demo.ts` regenerates it and runs one real, read-only Claude Code order to do so. It makes its window ignore the desktop's keyboard and mouse, after outside keystrokes, most likely Jack's, reached an earlier recording.
- Status: not ready. The GitHub repository is private.
