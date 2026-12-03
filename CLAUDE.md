# CLAUDE.md — soup-ai-playbook

This repo is the source of truth for how Soup works with AI. Read `constitution.md` first and follow it.

## Constitution
- `constitution.md` is the live version. Claude's Settings → personal preferences holds a pasted copy.
- Amend only on evidence: the same preference or correction seen 2–3 times. Propose the one-line change, wait for Soup's OK, then edit, log it in `CHANGELOG.md`, commit and push.
- After a change, remind Soup to re-paste it into Claude settings (and Grok, if relevant).

## Skills
- `skills/<name>/SKILL.md` holds the master copy of each of Soup's custom skills.
- To change a skill: edit it here first, commit and push, then update the account copy with the skill-proposal card (propose_skills) so Claude.ai matches the repo.
- New skill: add `skills/<name>/SKILL.md` here, then propose it the same way.
- If the account copy changed outside the repo, copy it back here before editing, so neither side loses changes.
- Keep skills generic: no project names, paths or slugs. Project details belong in each project's own repo or docs.
- Log every skill add/change in `CHANGELOG.md`.

## Commits
Small commits, plain messages: what changed and why.
