# SweetBoard for AI agents

[SweetBoard](https://sweetboard.app/) is a visual boards app: notes, to-dos, links, pictures and sub-boards laid out on boards, synced between the web, the desktop app and phones.

This repository connects your AI app to your boards. It holds:

- the **SweetBoard MCP server** (`https://lwpciroaysvfuonjyayx.supabase.co/functions/v1/mcp`), which reads and changes your own boards after you sign in with your SweetBoard account;
- four **skills**, the workflows that make the tools useful:

| Skill | What it does |
| --- | --- |
| [board-from-notes](plugins/sweetboard/skills/board-from-notes/SKILL.md) | Lays meeting notes, a transcript, a plan or a document out as a board: topics in columns, action items in task lists. |
| [save-to-board](plugins/sweetboard/skills/save-to-board/SKILL.md) | Saves what a conversation worked out (decisions, findings, open questions, next steps) to the board where the topic lives, tagged and linked, so it can be found later. |
| [research-board](plugins/sweetboard/skills/research-board/SKILL.md) | Turns sources into a research board: links grouped by theme with short notes, a summary that names its sources, a comparison table. |
| [tidy-board](plugins/sweetboard/skills/tidy-board/SKILL.md) | Finds duplicates, strays, stale tasks, empty boards and tags spelled two ways, and changes only what you approve. |

The connection from AI apps through your account is part of the Pro plan. Without it, the SweetBoard desktop app serves the same tools on your own computer, free: Settings › AI tools › *Only on this computer*.

## Install

### Claude Code

```sh
claude plugin marketplace add Makaronnz/sweetboard-skills
claude plugin install sweetboard@sweetboard
```

or, inside a session (Claude Code 2.1.275 or later), `/plugin install sweetboard --marketplace Makaronnz/sweetboard-skills`.

Then run `/mcp` in a session, pick **sweetboard** and sign in with your SweetBoard account.

### Gemini CLI

```sh
gemini extensions install https://github.com/Makaronnz/sweetboard-skills
```

### Other agents (Cursor, Codex, VS Code, Copilot, OpenCode and more)

Install the skills with [npx skills](https://github.com/vercel-labs/skills), which asks which agents to put them in:

```sh
npx skills add https://github.com/Makaronnz/sweetboard-skills
```

and add the MCP server address above to the app's MCP settings. SweetBoard's Settings › AI tools has a step-by-step guide per app, and a *Copy setup text* button whose text you paste into the AI app so it sets itself up.

## What the tools can do

Read boards and search them; add notes, task lists, links, boards, columns, documents and tables; edit, move and tag them; put things in the trash, from which you can restore them. Nothing is deleted for good. Details: [sweetboard.app/docs/ai-tools](https://sweetboard.app/docs/ai-tools).

Privacy: [sweetboard.app/privacy](https://sweetboard.app/privacy). Terms: [sweetboard.app/terms](https://sweetboard.app/terms).
