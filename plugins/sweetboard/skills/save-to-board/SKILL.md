---
name: save-to-board
description: Save what a conversation worked out to SweetBoard, so it can be found later. Use when the user says "save this", "remember this", "put this in SweetBoard", "add to my board", or ends a working session and wants a record of decisions, findings or next steps.
---

# Save to board

Keep the **lesson** of the conversation, not its transcript: what was decided, found, made and left open, written so the user (or another agent) understands it months later without this chat. SweetBoard's tools carry the reference for kinds, units and placing (the server's instructions, or its `guide` tool). Without SweetBoard's tools, say that SweetBoard must be connected first (Settings › AI tools in the app) and stop.

## Steps

1. **Find where it belongs.** `search` for the topic's key words and tags, and `list_boards`. Prefer the board the topic already lives on; an existing note on the same subject gets added to (`edit_note`) rather than a near-copy beside it. Done when you have one board id and know whether you are adding or extending.
2. **Write the record**, short and self-contained:
   - a title line saying what it is about and the date;
   - **Decisions** with the reason for each;
   - **Findings**: facts, numbers, commands, links that were hard to get;
   - **Open questions**;
   - **Next steps** as a task list, one task each.
   Leave out the back-and-forth that led there. Done when someone who never saw this conversation could act on it.
3. **Tag it** with the user's existing tags for the topic (`search "#tag"` shows them); invent one only when none fits.
4. **Link it**: where the record mentions a board or element that exists, write it as `[words](sweetboard:<id>)`.
5. **Save** with `add_items` (a note, plus a task list for the next steps) on the chosen board, in free space or, when layout does not matter, in its Unsorted tray. Done when the call succeeds; then tell the user where it went, by board name.

When the user asks what they saved before, `search` it and answer from the boards, naming each source by its board.
