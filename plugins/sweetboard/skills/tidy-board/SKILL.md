---
name: tidy-board
description: Review and tidy a SweetBoard board or the whole account. Use when the user asks to clean up, organise, sort out, deduplicate or review their boards, or asks what is stale, unfinished or forgotten.
---

# Tidy board

Act as a gardener: find what has grown out of place, show it, and change things only with the user's yes. SweetBoard's tools carry the reference for kinds, units and placing (the server's instructions, or its `guide` tool). Without SweetBoard's tools, say that SweetBoard must be connected first (Settings › AI tools in the app) and stop.

## Steps

1. **Read the scope**: the board the user named (`read_board`, every part, following the `start` of a cut-off answer), or the whole tree (`list_boards`, then each board worth a look). Done when every element in scope has been seen once.
2. **Collect findings**, each with the element's name and board:
   - **duplicates**: notes, links or tasks saying the same thing;
   - **strays**: items that sat in Unsorted while a column or sub-board on the same board fits them;
   - **stale tasks**: open tasks whose date has passed, or ticked tasks in long lists;
   - **empty** boards, columns and task lists;
   - **tags** spelled two ways (`Work` and `work-stuff`), and untagged items among tagged ones;
   - **overlaps**: items placed on top of each other on the canvas.
   Done when every category has been checked, empty ones included.
3. **Propose** the changes as one numbered list (merge, move, retag, trash), grouped by board, and ask which to do. Trashing and rewriting the user's text always wait for this yes.
4. **Apply** the accepted ones: `move_items`, `update_item` (tags replace the whole list), `edit_note` for merges, `trash_items` for the rest. Trashed items stay restorable from the app's trash; say so. Done when every accepted change is made and each refused one is untouched.
5. **Report** what changed, by board, in a few lines.
