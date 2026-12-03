---
name: "agimat-level-sheet"
description: "Design a whole Agimat level (Bicol/Filipino myth pixel platformer) as a level sheet plus one mock page with every zone and the full cast. Use when planning or redesigning any Agimat level."
---

# Agimat level sheet

Agimat is a single-file HTML pixel-art platformer based on Bicol and Filipino myths. Levels are designed whole, mock first, then built.

## Where things live
In the Agimat repo: level sheets in `docs/levels/`, mock pages in `mocks/level<N>/`, sprite grids in `sprites/l<N>/`, bots in `tools/`. Save each new sheet, mock and sprite source there (commit + push) as well as publishing the mock.

## Inputs
Level number, theme, creatures, boss and story beat. If any are missing, propose them from Bicol/Filipino myth and ask in one line.

## 1. Level sheet (fill in every field)
- **Level / title / myth source**
- **Story beat**: what happens and why the hunter is here (1–2 lines)
- **Time of day**: follows when this level's monsters are active. Night levels are quiet, with few NPCs and animals.
- **Zones**: for each, give name, time of day, layout idea, hazards and new mechanic
- **Cast**: creatures, boss and NPCs, with behaviour and frame list (idle / move / attack / hit)
- **Boss fight**: phases, tells, and where the boss bar sits (it must not cover the fight)
- **Fair-jump check** (required)
  - Every required gap lands with a **full jump**, with margin.
  - A **tap jump** never strands the player. Landing spots are wide enough for short hops.
  - Stepping stones meet the minimum width.
  - Sinking or moving rafts: check the order going forward, and confirm the player can't get stuck.
- **Open questions** (if any)

## 2. Mock page (one artifact)
- Every zone shown in its own time of day.
- The full cast, with animation frames laid out.
- Phone size, with a portrait and landscape preview.

## Art rules
- Sprites are hand-drawn on character grids with **3 inks** and few frames. No "Lego"/procedural box characters.
- The hunter uses the **"A Sturdy"** body and throws salt with the **free hand**.
- **Dungkit** style is for the spirit world only.
- For look choices inside the level (palette, boss design), use `mock-options`.

## 3. After Soup says "add it"
- Build into the live game following `html-app-ship`: bot jump and boss tests, portrait and landscape screenshots, publish.
- Don't rename the `amulet-` save keys without a migration.
- Update `docs/agimat-status.md` (same commit as the build) and the level table in `docs/design-doc.md`.
- Reply briefly: what changed / what to try. End with the chat-length line.