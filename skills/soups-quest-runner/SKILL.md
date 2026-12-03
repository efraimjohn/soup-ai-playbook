---
name: "soups-quest-runner"
description: "Run a Soup's Quest job search (quest ai, pb or jp): search PH and international boards, score, dedupe and save ranked leads. Use on a JOB_SEARCH comment or when asked to run a quest."
---

# Soup's Quest runner

Runs one job-search pass for Soup's Quest (the job-lead tracker artifact) and saves ranked leads.

## Inputs
- **quest**: `ai` (AI/ML-leaning dev roles), `pb` (Java / Spring Boot / SAP Commerce dev roles), or `jp` (Japanese-speaking or Japan-linked dev roles). If missing, ask once; if unattended, run all three.
- If the Career project's runbook doc is available, read it first. Its database schema and field names override this file.

## Candidate profile (for scoring)
- Senior Java developer, ~10 years. Java, Spring Boot, SAP Hybris / SAP Commerce Cloud.
- Based in Taguig, Metro Manila. Wants dev work, not support.
- JLPT N5 passed, studying for N4.

## Steps
1. **Search**: PH boards (e.g. JobStreet, LinkedIn PH, Kalibrr, Indeed PH) and international/remote boards. Target up to **15 local + 15 international**.
2. **Filter**
   - Only real openings you actually saw on a page. Never pad the list.
   - Prefer posts ≤30 days old. Drop anything >60 days.
   - Drop support/helpdesk-only roles.
3. **Score** (highest first)
   - Stack fit to the profile and quest
   - Location: BGC / Taguig / Makati / remote first, then rest of Metro Manila, then others
   - Direct employers ahead of agencies
   - Seniority match
4. **Record per lead**: title, company, direct/agency, location/remote, salary **exactly as posted or null**, post date, URL, score, and for `jp` the **JLPT level the post asks for** (or null).
5. **Merge with `leads/<quest>`**
   - Dedupe by URL, then by company + title.
   - Mark rank moves (▲/▼, new).
   - Mark leads no longer listed as **closed**. Don't delete them.
6. **Save** to the artifact's database (`leads/<quest>`).
7. **Reply** in the JOB_SEARCH thread with one line, e.g. `pb: 12 local / 9 intl · 4 new · 2 closed · top: <title> @ <company>`.

## Rules
- Concise output. No essays.
- Never invent salaries, dates or postings.
- If a board can't be reached, say which one in the reply line and continue with the rest.