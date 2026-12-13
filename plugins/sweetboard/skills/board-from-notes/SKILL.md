---
name: board-from-notes
description: Turn text into a SweetBoard board. Use when the user gives meeting notes, a transcript, a plan, a brainstorm, a document or a list and wants it laid out on a board, or asks to "put this on a board".
---

# Board from notes

Lay the user's material out as a board they can see at a glance and keep working on. SweetBoard's tools carry the reference for kinds, units and placing (the server's instructions, or its `guide` tool): follow them for every call. Without SweetBoard's tools, say that SweetBoard must be connected first (Settings › AI tools in the app) and stop.

## Steps

1. **Find the home for it.** `list_boards`, then pick the board the material belongs on, or the board to make a new sub-board on. When the user named none and no board fits plainly, make a new board on home titled after the material. Done when one board id is chosen.
2. **Read that board** with `read_board`, so new items go into free space and reuse its tags. Done when you know the lowest bottom and the right edge of what is there.
3. **Shape the material** into the board's kinds:
   - a heading note naming the whole, at the top left;
   - one **column** per topic, theme or speaker, holding its notes and links;
   - every action item in a **task list** (with the owner and date in the task's text when given);
   - decisions in one note headed `## Decisions`, open questions in one headed `## Open questions`;
   - web addresses as **link** items, long passages as a **document**, figures as a **table**.
   Done when every point of the source sits in exactly one item, with nothing summarised away that the user would look for.
4. **Add it in one `add_items` call** per parent, columns side by side in a row (each 34 units wide, 3 apart), under the heading. Done when the call succeeds.
5. **Report** in two or three lines: the board's name, what went where, and anything you left out and why.

Keep the user's own wording in notes; summarise only when they asked for a summary.
