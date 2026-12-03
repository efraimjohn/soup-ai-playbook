---
name: "project-resume"
description: "Pick up one of Soup's long-running projects in a new chat (Agimat, Java hub, Japanese study hubs, Soup's Quest). Use on \"continue X\", \"resume\", \"ok go\" or a fresh chat in an ongoing project."
---

# Project resume

Goal: a new chat is working within one step, with no re-explaining from Soup.

## Steps
0. **If the project has a GitHub repo** (named in the project instructions or the status doc), clone it first and work from it. The repo is the source of truth; don't start from Project knowledge or artifact copies.
1. **Find the state docs** in the repo or project (in this order): STATUS.md / `<project>-status.md`, design rules, data/plan docs, the project instructions.
2. **Fetch the latest app file**: the newest upload, live artifact or repo HEAD, whichever is newest.
   - Artifacts: read the source with the artifact file tools (pass `paths`, e.g. `index.html`). Don't rebuild from older project copies.
   - If two copies disagree, use the newest and say which one.
3. **Report in 3 lines max**
   - **Now:** what state it's in (last shipped change)
   - **Next:** the next unchecked item
   - **Blockers:** anything stale, missing or parked (or "none")
4. If Soup said "ok go" / "resume", start the next item right away. Don't wait for approval.

## While working
- Long builds: checkpoint STATUS after each finished item, so a chat that ends suddenly loses nothing.
- Send short progress lines between items, not essays.
- Follow the project's standing rules (e.g. the chat-length line for Agimat, 2-column max for the Java hub).

## Before a chat gets long
- Update STATUS with: done, in progress (exact file + spot), next.
- Only call the chat full when it really is close to full. Don't call it early.