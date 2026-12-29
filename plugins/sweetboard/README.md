# SweetBoard

Connects your AI app to your [SweetBoard](https://sweetboard.app/) boards through the SweetBoard MCP server, and adds four skills:

- **board-from-notes**: lays meeting notes, a transcript, a plan or a document out as a board.
- **save-to-board**: saves what a conversation worked out (decisions, findings, open questions, next steps) where the topic lives.
- **research-board**: turns sources into a board grouped by theme, with a summary that names its sources.
- **tidy-board**: finds duplicates, stale tasks, empty boards and messy tags, and changes only what you approve.

Install in Claude Code with `/plugin install sweetboard --marketplace Makaronnz/sweetboard-skills`, then run `/mcp`, pick **sweetboard** and sign in with your SweetBoard account. The connection through your account is part of the Pro plan; the desktop app also serves the tools on your own computer for free (Settings › AI tools).

## What it connects to

The plugin holds text only: four skills and the address of one server, `https://mcp.sweetboard.app`, run by SweetBoard. It runs no code on your computer and has no hooks. The server gets the tool calls your AI app makes (for example the text of a note to add, or words to search for) and answers from the boards of the account you signed in with. Nothing goes to any other service, and nothing is deleted for good: removed items wait in SweetBoard's trash.

Take the access away at any time in SweetBoard under Settings › AI tools. Problems: [troubleshooting](https://sweetboard.app/docs/ai-tools#trouble) or hello@sweetboard.app.

Docs: [sweetboard.app/docs/ai-tools](https://sweetboard.app/docs/ai-tools). Privacy: [sweetboard.app/privacy](https://sweetboard.app/privacy). Terms: [sweetboard.app/terms](https://sweetboard.app/terms).
