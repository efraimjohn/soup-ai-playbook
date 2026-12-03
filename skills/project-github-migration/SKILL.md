---
name: "project-github-migration"
description: "Move one of Soup's Claude Projects (Java hub, Japanese study hubs, Agimat, etc.) into a GitHub repo as the single source of truth, with every relevant file. Use on \"migrate X to GitHub\" or \"set up a repo for X\"."
---

# Project → GitHub migration

Goal: one repo holds **everything** the project needs (live app, docs, sources, mocks, tools), checked byte-for-byte, with a workflow so future chats work from the repo. Keep replies short; stop where marked.

## 0. Inputs
- Repo name. If Soup gives only a name, find the owner with `list_repos` (query = name). Never guess. Note the exact case GitHub reports.
- If the repo doesn't exist or access fails: stop and say exactly what to fix (create an empty repo, grant the GitHub app access). Don't create it yourself.

## 1. Connect
- `add_repo` with push access, clone, `register_repo_root`. An empty repo is fine (first push creates `main`).
- `register_repo_root` only accepts the path `add_repo` names (usually `/home/claude/<repo>`). Clone straight there; if a working folder already uses that path, move it aside first (e.g. `<repo>-work`).
- If `main` already has files, list them first. Never force-push or overwrite.
- If Soup renames the repo mid-way: `git remote set-url origin <new url>`, fetch to confirm, and give the updated project-instruction line with the new name.

## 2. Inventory — then STOP for Soup's OK
Search **every** source; don't assume Project knowledge is complete.
1. **Live app(s):** `list_artifacts`, pick the project's artifacts by title. For each: `list_files`, then `read_file` with `paths` (all files: html, icons, manifest, json). Note slug + version. Copy into a staging folder and **check every sha256** against `list_files`.
   If the app is sent as a file (no artifact), the newest working copy is the live app: prove it by rebuilding from the sources and checking the output is byte-identical.
2. **Project knowledge:** `project_info` for the doc list and the size used. Don't `project_read` every doc: small docs come back inline and a big project would flood the context. The docs are mirrored on disk at `/mnt/project/`, named with `/` turned into `_` (`claude/kanji-hub/tools/build.py` → `claude_kanji-hub_tools_build.py`). Copy from there with a script that maps names back to paths using the known subfolders. Spot-check one doc against `project_read` first, then sha256-check every copy.
3. **Other artifacts:** mocks, option pages, data pages, Docs-type artifacts (design docs, plans).
4. **Uploads:** zips/files Soup attached (unzip each into its own empty folder).
4b. **This chat's working folder and scratchpad:** test and helper scripts often exist only there and vanish with the session; collect them now.
4c. **Stale copies in Project knowledge:** compare dates and content (e.g. a `pending/` folder holding newer versions of `lessons/`); say which copy wins.
5. **Things only old chats have** (test bots, screenshot scripts, build scripts): if the status doc mentions tools that aren't saved anywhere, give Soup this prompt for the old chat:
   ```
   Did you (this chat) write or run the <project> test tools: <list, e.g. bots, screenshot scripts, build/data scripts>? Answer yes or no first.
   If yes: send me that code as files, complete and runnable, not summaries. I'm moving them into my GitHub repo's /tools folder.
   If no: tell me which <project> chat you think did them, so I can check there.
   ```

Show one table: **file | source | repo path | size | keep/skip (reason)**. Flag duplicates and stale copies and say which wins (live artifact > newest doc > older copies). Flag broken references (e.g. `require` of renamed files). Then **ask**:
- Anything that looks like a **separate project** (similar names, shared themes) — ask before including. Never assume.
- Open choices (e.g. should the repo copy of a Claude Doc replace the Doc as the editable version).
- Give each question a stated default ("included unless you say no"), so a bare "ok" means go with the defaults.
- Ask in plain words, not repo jargon: for the folder layout, show the short tree and say what moves ("`kanji-hub.html` becomes `app/kanji-hub.html`; direct links to the old path stop working").
- Ask whether old mocks and option pages are still wanted; Soup may not need them.

Don't commit anything before Soup says OK.

## 3. Layout (adjust only with a reason)
```
/app/ or /game/   live app (source of truth) + every file the artifact serves
/docs/            status doc, design/data docs; /docs/<area>/ for per-item sheets
/src/ or /sprites/ or /data/   sources that build the app (decks, sprite grids, JSON)
/mocks/<topic>/   approved + option mocks
/tools/           tests, bots, screenshot + build scripts (+ README)
README.md         what it is, file map, run/test/publish, workflow
.gitignore        screenshots, out/, node_modules, *.png in root
```

## 4. Copy rules (completeness)
- Artifact files: copy the saved files from `read_file` with `paths`; never retype. Verify sha256.
- Project docs: copy **verbatim** (they come back as text). Commit the verbatim copy first; make path/wording updates in a later commit so the history proves the copy was faithful.
- **Docs-type artifacts:** `read` the tab node with the prose engine (`payload {"kind":"view"}`) and convert its XML to Markdown with `tools/doc2md.py` (in the Japanese-Study-Hubs repo; copy it). Only large results (~50 KB+) are saved to disk; a small doc comes back inline, so write its Markdown carefully from the XML shown. Export results arrive inline as base64 and can't be decoded by hand. Embedded diagrams become a one-line `[Diagram in the original Doc: <caption>]` note. Start each `.md` with a line naming the Doc's link, rev and copy date. One `.md` per tab.
- Make tools runnable from the new layout (fix default paths, `require` names); run each one once against the live app. Don't rewrite their logic.
- First grep for absolute paths (`/home/claude/…`, `/mnt/user-data/…`, `/tmp/…`). Scripts that read folders from old chats are one-off patchers: their inputs are gone and the live app has moved on. Don't try to revive them. Run the self-contained ones; if a rebuild doesn't match the live file byte for byte, the live file is the source of truth. Say so in the README ("don't rebuild and replace the app file") and list which scripts still run.
- Run the project's own Python without `-I`, or its local imports (`from conj import …`) fail.
- Prefer paths relative to the script (`__dirname`, `Path(__file__)`) over absolute paths, so tools work from any clone.

## 5. Commit + push + verify
- Logical commits: app, docs, sources, mocks, tools, README/workflow. Clear messages; end with the session's attribution lines.
- Push (`push.negotiate=true`). If GitHub says the repo moved, set the remote to the URL it gives.
- **Verify from a fresh clone:** file count matches the inventory, the app file's sha256 equals the live artifact's (or the latest build), and the test tools pass. If there is a build script, rebuild in the clone and confirm `git status` stays clean.
- Keep a manifest (original path → repo path → sha256) while copying, and re-check every file against it in the fresh clone. Apps Soup uploaded: compare byte-for-byte with the uploads.
- Report: commit list, file count, test results, anything not saved and why.

## 6. Workflow (write into README + status doc)
- Repo is the source of truth; pull before every change.
- Edit in the repo → html-app-ship checks → commit + push with the status doc updated **in the same commit** → publish the artifact from the repo file → log artifact version + commit hash in a **publish log** in the status doc.
- Apps sent as a file instead of published: keep a **send log** (date + commit) in the status doc instead of a publish log.
- New chats clone the repo first (project-resume).
- In the status doc: add the repo link, replace "get the source from the artifact" steps with repo steps, update moved paths, start the publish log with the current live version.

## 7. Hand-offs to Soup
- **Project instructions:** give the **whole** new instruction text (existing rules kept, repo rules added), ready to paste. Don't give fragments.
- **Skills:** if a project-specific skill should point at repo folders, propose an edit. Keep generic skills (project-resume, html-app-ship, mock-options …) **project-neutral**: no project names or repo names in them; the repo name lives in the project instructions.
- **Repo look (optional):** add the app icon at the top of the README; the GitHub social preview image must be uploaded by Soup (Settings → General → Social preview), e.g. a 1200×630 share card.

## 8. Cleanup — ask first
Say how much Project storage it frees (`project_info` shows used vs max); a nearly full project is a good reason to clean up.
List Project-knowledge docs now safely in the repo (verbatim copy committed). Delete nothing until Soup says yes. Then delete them and replace the status doc with a 2-line pointer: "Moved to GitHub <owner>/<repo> (main). Clone it first; read docs/<status>.md and README.md."

## Pending list
Whenever Soup asks "pending?", list only what's still open and who owns it (Soup vs Claude), numbered, one line each.