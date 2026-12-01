# Routing

This file says which agent takes which kind of work. [yes-chef](../../yes-chef) reads the table to route an order that doesn't name its station with an `@` tag. Rows are checked top to bottom, and the row with the most matching words wins. The row with no words takes anything else.

A station is an agent that answers in yes-chef's thread view, or a chat site that opens in the browser with the request copied:

- Agents: `claude` (Claude Code), `codex` (Codex), `grok` (Grok Build), `local` (the local model through Ollama).
- Chats: `chatgpt`, `grok.com`, `claude.ai`.

The reviewer is the agent that runs Pancake's `check` on a finished order, when Jack asks for a review. Leave it empty for no reviewer.

| Kind of work | Words that suggest it | Station | Reviewer |
| --- | --- | --- | --- |
| Coding | fix, bug, build, refactor, test, implement, feature, code, commit, pr, release | claude | codex |
| Research on X | x, twitter, tweets, trending, research, people saying, sentiment | grok.com | |
| Anything else | | claude | |
