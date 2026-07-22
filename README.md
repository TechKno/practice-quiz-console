# Practice Quiz Console

A single-file, offline quiz engine for exam revision, plus a 500-question CompTIA Security+ (SY0-701) practice bank.

## Quick start

1. Open `practice-quiz-console.html` in any modern browser (no server or internet needed).
2. Click **Choose CSV file** and select `secplus-questions.csv`.
3. Pick your modules, question count and options, then start a round.

The loaded set is remembered in the browser (localStorage), along with which questions you have already seen.

## Features

- Runs entirely client-side — one HTML file, no dependencies
- Per-question option shuffling, so answer positions are randomised every time
- Single-answer and **choose-two** questions (exam-style, all-or-nothing scoring)
- Reveal answers after each question (learning mode) or at the end (exam simulation)
- Optional 60-second per-question timer and configurable pass mark
- Per-module score breakdown and full answer review with explanations
- "Exclude seen questions" tracking per question set
- Keyboard-first: A–F / 1–6 to answer, Enter to lock in / advance

## Question set

`secplus-questions.csv` contains 500 questions across 17 modules aligned to the CompTIA SY0-701 objectives (module structure follows the Sybex study guide chapters). UK spelling is used; the live exam uses US spelling.

## Bring your own questions

The engine is course-agnostic. Any CSV with these columns works:

| Column | Required | Notes |
|---|---|---|
| `module` | yes | Number or name; used for grouping |
| `question` | yes | The question text |
| `a`–`d` | yes | Answer options |
| `correct` | yes | One letter `A`–`F`, or two letters (e.g. `BD`) for choose-two |
| `id` | no | Stable id for seen-tracking |
| `module_name` | no | Friendly module label |
| `explanation` | no | Shown after answering / in review |
| `e`, `f` | no | Optional 5th/6th options |

A blank template can be downloaded from the load screen.
