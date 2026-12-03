---
name: "html-app-ship"
description: "Safe patch-and-ship checklist for Soup's single-file HTML apps and games (study hubs, Java hub, Agimat, BestJob4U). Use whenever editing, rebuilding or publishing one."
---

# HTML app ship

Soup's apps are single offline HTML files, sometimes also edited by Grok. Every change follows this checklist.

## Before editing
1. **Use the latest copy**: if the project has a GitHub repo, `git pull` and edit the repo file; the repo is the source of truth. Otherwise the newest upload, the live artifact, or the repo HEAD, whichever is newest. If unsure, ask which one. Never patch a stale copy.
2. Read the project's STATUS / design rules if present.
3. Note every **localStorage key** and saved-data structure (stars, SRS, progress, saves).

## Editing rules
- **Never** rename, reset or drop storage keys or saved progress. If a rename is truly needed, add a migration that copies old → new, and keep the old key readable.
- Make targeted edits. When replacing one entry in a list or object (e.g. one deck), confirm the neighbouring entries are still there afterwards.
- Escape inserted text safely. Watch for `$`, backticks and `${` inside template strings and `String.replace` patterns.
- Reuse existing components and styles. Don't add parallel versions.
- Keep any design-rule comments in the HTML up to date.

## Checks before shipping
1. Syntax check the JS (e.g. extract the scripts and run `node --check`).
2. Diff against the previous version. Confirm only the intended parts changed and no entries vanished.
3. Headless render (Playwright if available): open the app, open every deck/level/screen that was touched, check the console has no errors.
4. Screenshots at the target device in **portrait and landscape**. Look at them.
5. Games: run the bot checks for jumps/boss if the project has them (in a repo, look in `tools/` and its README).
6. If something can't be checked here (e.g. Maven blocked), say exactly what was only read and not run.

## Ship
- Repo projects: commit + push first, with STATUS updated **in the same commit**; then publish the artifact from the repo file; then log the new artifact version next to the commit hash in STATUS and push.
- Send or publish **only the final HTML**, not build scripts or old standalone files.
- Update STATUS (what changed, what's next) on every ship, not just at the end of a chat.
- Reply in 2–3 lines: **what changed / what to try**.