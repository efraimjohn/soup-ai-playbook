---
name: "study-deck-builder"
description: "Build or grow Soup's study decks and question banks (JLPT N5/N4 hubs, Java hub decks) from sources, with verified facts and a References page. Use for new decks, lessons, quizzes or exam batches."
---

# Study deck builder

## Common flow
1. **Gather sources**: uploaded .apkg, textbook indexes, lists, zips, or outside research. Note each source.
2. **Merge and dedupe**, then cross-check facts against a second source. Flag conflicts instead of guessing.
3. **Plan** in a short list (sections, target counts). For a new deck, get an OK before writing content.
4. **Write in batches** by section or question type. Keep each batch to its target count.
5. Every deck has a **References page** linked from its footer.
6. Build into the app, then follow the `html-app-ship` checklist (latest copy, storage keys untouched, send only the hub HTML).

## JLPT rules (Japanese Study hubs)
- Kanji and vocab are limited to Soup's N5/N4 decks.
- Put furigana on kanji.
- Follow the real JLPT format per 問題 type:
  - 文字・語彙: 漢字読み, 表記, 文脈規定, 言い換え類義, and 用法 for N4
  - 文法: 文の文法1 (選択), 文の文法2 (並べ替え ★), 文章の文法
- Banned: "what does this sentence mean" questions, and reusing lesson example sentences in exams.
- Answer feedback: show the correct answer **with its reading**. Explanations go in **labeled rows** (Answer / Why / Other options), with a short note on each wrong option. No single block of text.
- Bank files are generated with Python, then built into the HTML.
- Quizzes match the Daily Review (SRS) design, including its answer sounds and animation.
- New Anki decks use the naming "JLPT N[level] [by SaC] :: [Deck Type]".

## Java rules (Java hub)
- **New deck**: plan file → empty "Planned" deck in the hub → lessons in numbered files → rebuild `java-hub.html` → send only the HTML.
- **Growing a deck**: add new `-N.txt` lesson files. Don't rewrite old ones unless asked.
- One code statement per line, and one item per line in lists.
- Actually run every stated output. Say clearly what was **run**, **compiled** or **only read** (e.g. Spring/JPA/AWS code when Maven is blocked). Don't trust outside "it compiles" tables without checking.
- Tag "Try it" steps as **Tablet**, **Colab** or **PC later**.
- Exam facts (OCP 21, Spring, AWS DVA-C03) are checked against official sources.
- Layout: never more than 2 columns, and it must look good on the tablet in portrait and landscape.

## Reply
Short: what was added (counts), what was verified, what's next.