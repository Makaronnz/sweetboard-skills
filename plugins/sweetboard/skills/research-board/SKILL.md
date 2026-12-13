---
name: research-board
description: Build a SweetBoard research board from sources. Use when the user asks to research, compare or collect material on a topic onto a board, or hands over a set of links, papers or articles to organise.
---

# Research board

Turn sources into a board where each source is visible, summarised and grouped, and the conclusions sit on top. SweetBoard's tools carry the reference for kinds, units and placing (the server's instructions, or its `guide` tool). Without SweetBoard's tools, say that SweetBoard must be connected first (Settings › AI tools in the app) and stop.

## Steps

1. **Gather the sources**: the user's links and files, plus what your own search finds when the user asked you to research. Read each one you cite; a source you could not open is said so, never summarised from its title. Done when every source has been opened or marked unreadable.
2. **Group them** into three to six themes (or one group per option, for a comparison).
3. **Find or make the board**: `search` and `list_boards` for an existing board on the topic; otherwise a new board titled after the question. `read_board` it for free space and tags.
4. **Lay it out** in one `add_items` call:
   - a heading note with the question;
   - a **Summary** note: the answer so far in a few lines, each claim followed by the source it rests on;
   - one **column** per theme, each source in it as a **link** item followed by a note of two to four lines: what it says, and how far to trust it (date, who wrote it);
   - for a comparison, a **table** with one row per option and the criteria as columns;
   - a **task list** of what is still to check.
   Done when every source is on the board under one theme, and every claim in the summary names its source.
5. **Report** the board's name and the summary's main point in two lines.
