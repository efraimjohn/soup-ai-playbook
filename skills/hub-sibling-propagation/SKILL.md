---
name: "hub-sibling-propagation"
description: "Apply one change across all of Soup's matching Japanese study hub files (N4/N5 × kanji/vocab/grammar and siblings) without losing progress. Use for any feature or fix to one hub."
---

# Hub sibling propagation

A change to one hub usually belongs in its siblings. Do it in one pass.

## Steps
1. **List the matrix** of files that could get the change:

   |        | Kanji | Vocab | Grammar |
   |--------|-------|-------|---------|
   | **N4** | ?     | ?     | ?       |
   | **N5** | ?     | ?     | ?       |

   Add other apps if relevant (N4 reader, N4 mock, JP Quick Ref, phrasebook). Mark each ✓ apply / ✗ skip, with a one-word reason. Show the matrix to Soup in one line per file.
2. **Get the latest copy of each file**. If a needed file wasn't uploaded in this chat, ask for it. Never patch from an older project copy, since Grok also edits these files.
3. **Patch the first file**. If it's a visible change, use `mock-options` first.
4. **Port the change to each sibling**, adapting it to that hub:
   - Keep each hub's own themes. N4 is green, N5 is orange.
   - Keep each hub's own storage keys. Never reset stars, SRS or progress.
   - Reuse that hub's existing parts. Don't paste in foreign CSS or JS.
5. **Check each file** using `html-app-ship`: syntax, render, open the touched screens, confirm saved progress still loads.
6. **Deliver** all patched files together, plus a short table: file → changed / skipped.

## Rules
- Don't send old standalone files once a combined hub exists. Send only the combined hub.
- If a sibling's structure differs too much to port cleanly, say so and propose the smallest equivalent change.