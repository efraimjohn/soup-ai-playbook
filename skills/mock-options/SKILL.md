---
name: "mock-options"
description: "Mock-first design loop for Soup's apps and games: show 2–4 options at real phone/tablet size, wait for a pick, then apply it. Use before any UI, layout, look or sprite change."
---

# Mock options

Soup decides designs by picking from options. Never apply a visible change to a real file before Soup picks.

## When to use
Any change to layout, look, theme, tiles, buttons, sprites, logos, animations or screens. Exception: a tiny fix Soup already specified exactly (e.g. "make the button green").

## Steps
1. **Target device**: use the project's device. Japanese Study = phone. Java hub = Android tablet, portrait and landscape. Agimat = phone, portrait and landscape. Unknown = phone.
2. **Read the project's design rules first** (project instructions, or the design-rule comments in the HTML). Every option must already obey them. Don't offer options that break a standing rule.
3. **Build one mock page**
   - 2–4 options side by side, labeled A / B / C / D, at real device size.
   - Show them on real screens with real content, not lorem ipsum.
   - One-line caption per option saying what differs.
   - Pixel art: hand-drawn grids, 3 inks, few frames. No procedural box characters.
4. **Self-check before showing**: no subtitles in title bars, no counts repeated in titles, no pop-ups/dropdowns/tiny pills, ≤2 columns on tablet, nothing low-contrast or "too low-key". Fix anything that fails.
5. **Stop and ask**: "Pick A/B/C (mixes like 'A with C's header' are fine)."
6. **After the pick**
   - Patch the **latest uploaded** file, not an older copy.
   - Apply it to sibling files if the project has them (e.g. N4 and N5 hubs).
   - Add the decision as a one-line rule in the project's design rules so it isn't re-litigated.
7. **Reply briefly**: what changed + what to try.

## Rules
- Mixes are normal. Merge exactly the parts named.
- If Soup reverses a past pick, follow the new one and update the rule. Don't argue it.
- Keep replies short.