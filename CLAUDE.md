# Spanish Study Guide

Single-page static site (`index.html`), built from the user's weekly one-hour iTalki lessons.

- Content lives in the `LESSONS`, `GRAMMAR`, `CHANNELS`, `TASKS` and `HABITS` arrays at the top of the `<script>`. A new lesson is one new `LESSONS` entry; vocabulary, flashcards, quiz and stats pick it up automatically. Lesson filter chips appear once there are two or more lessons.
- Words take `es`, `en` (meanings separated by `;`, the first is used in quizzes), optional `art` (el / la / los / las), `pos` and `kind: 'phrase'` for expressions.
- `PLAN` (+ `PLAN_START`) is the tutor's 8-week program shown at the top of Lessons: 4 two-week stages, each with a challenge; the current week is computed from the date. `HABITS` is the tutor's weekly practice list, target `PRACTICE_TARGET` days/week.
- GRAMMAR entries with `verbs: 'tense' | 'stem' | 'inf' | 'reflexive' | 'like'` (tenses, stem-changing, verb + infinitive, reflexive, verbs like gustar) show on the Verbs page instead of Grammar; Verbs also lists every verb. Words with `natural: true` (phrasing the tutor flags as natural) show on the Natural page.
- Lessons can have `notes: [[spanish, english]]` (things the tutor writes down in class, with audio).
- `REPEAT` ([spanish, english]) is the Repeat list at the top of Practice: phrases the user names to say aloud over and over; each has play and a loop button (plays, pauses about as long as the phrase, plays again). Recorded by generate_audio.py.
- `class-notes/<date>.txt`: the tutor's class chat, pasted by the user and held for that date's lesson entry; turn it into `notes` when the lesson is added.
- Notes page (`#notes`): the user's free-form notes, saved in that browser's localStorage (`es.notes`, newest first; not shared between devices). Claude can't read them: the user taps Copy all and pastes them into the chat, and Claude works them into the right sections (lesson notes, words, Repeat, etc.).
- Lessons can have `homework: { title, url, tasks: [...] }` (title and url optional); tasks are checkboxes saved in `es.homework`.
- `REMINDER` is the homework banner at the top of every page: `tasks: [{ t, url? }]`, checkboxes saved in `es.homework` as `due:<index>` (append new tasks rather than reorder, or saved checks shift). Hidden when `tasks` is empty.
- Lessons can have `corrections: [[what I said, correct version, short note]]`; only the correct version is shown (with audio). The user wants only what's right: never show the wrong form, and notes state the rule without mentioning the mistake.
- Source for each lesson: iTalki's AI lesson summary (vocabulary, expressions, grammar, error corrections) on the lesson's page, read in the built-in browser panel (the user signs in there; Claude in Chrome hasn't connected). Spanish lessons only (teacher: Profesora Gisela), usually Mondays 9:00, 60 min (sometimes moved). Summary URL: https://www.italki.com/en/mylessonsummary?role=student&lid=<lesson id>; the lesson page also lists links the tutor shared. Ignore the Mandarin/Macedonian lessons in the same account.
- `BOOKS` (Reading page): books the user reads in Spanish. Each has words (with optional `note`), conjugation `tables`, `passages` [es, en, note] shown as Lines, and `notes`. Book words join vocabulary, flashcards and quiz as a deck named after the book; passages get audio.
- Lessons can have `pictures: { src, blank, title, url }`: a picture chart shown in the lesson without words, with a Show words button (Lección 4: ProfeDeELE's acciones habituales chart, from the user's screenshots, in `materials/`).
- Words can have `img`: the flashcard shows the picture on the front and the Spanish (+ English) on the back. The `acciones` set (deck “Acciones habituales”) is the 24 pictures cropped from that chart (`materials/acciones/01–24.webp`, chart order); Lección 4's picture block links to it via `pictures.deck`.
- Tutor PDFs go in `materials/` and are linked from the lesson's `materials`.
- Voice: ElevenLabs model eleven_v3 with language_code es (the user chose it by ear; multilingual v2 had an English accent). The free plan can't use library voices via the API; a native voice needs the paid Starter plan. The free plan has ~10,000 characters a month; a full re-record is ~3,700.
- Audio: the GitHub Action `.github/workflows/audio.yml` runs `generate_audio.py` on every push to main that touches index.html, commits new clips and requests a Pages rebuild (needs the repo secret `ELEVEN_API_KEY`). So sessions without `.env` (cloud/phone) get audio too; pull before the next change.
- Audio: recorded ElevenLabs clips in `audio/` + `audio/manifest.json`. After adding content, run `python3 generate_audio.py` yourself (the key is in the git-ignored `.env`) and commit the new clips; don't ask the user to run it. The browser voice is only a fallback, and the user dislikes it.
- Published on GitHub Pages: https://skiproads01.github.io/spanish-study-guide/ (repo SkipRoads01/spanish-study-guide, branch main). Push after each change.
- Progress (learned words, daily practice) is in localStorage under `es.learned`, `es.practice`, `es.challenges` and `es.book` (the flashcard book: cards set aside with the +📕 button; shows as a book deck/filter chip once non-empty).
- The user doesn't want explanatory filler copy on the site.
- Preview: `python3 -m http.server 8124` (see `.claude/launch.json`).
