# Practice Quiz Console

A single-file, offline quiz engine for revision on any subject. Point it at a CSV of questions — any course, any topic — and it runs entirely in the browser with nothing to install.

## Quick start

1. Open `practice-quiz-console.html` in any modern browser (no server or internet needed).
2. Click **Choose CSV file** and select a question set — your own, or the included sample.
3. Pick your modules, question count and options, then start a round.

The loaded set is remembered in the browser (localStorage), along with which questions you have already seen, so it picks up where you left off next time.

## Features

- Runs entirely client-side — one HTML file, no dependencies, works offline
- Course-agnostic: load any CSV that follows the simple format below
- Per-question option shuffling, so answer positions are randomised every time
- Single-answer and **choose-two** questions (exam-style, all-or-nothing scoring)
- Reveal answers after each question (learning mode) or at the end (exam simulation)
- Optional 60-second per-question timer and configurable pass mark
- Per-module score breakdown and full answer review with explanations
- "Exclude seen questions" tracking, kept separately per question set
- Keyboard-first: A–F / 1–6 to answer, Enter to lock in / advance

## CSV format

Any CSV with these columns works:

| Column | Required | Notes |
|---|---|---|
| `module` | yes | Number or name; used for grouping and filtering |
| `question` | yes | The question text |
| `a`–`d` | yes | Answer options |
| `correct` | yes | One letter `A`–`F`, or two letters (e.g. `BD`) for choose-two |
| `id` | no | Stable id for seen-tracking |
| `module_name` | no | Friendly module label shown in the UI |
| `explanation` | no | Shown after answering and in the review |
| `e`, `f` | no | Optional 5th/6th options |

A blank template can be downloaded from the app's load screen.

## Included sample set: CompTIA Security+ (SY0-701)

`secplus-questions.csv` is a ready-made bank of 500 questions across 17 modules aligned to the CompTIA Security+ SY0-701 objectives (module structure follows the Sybex study guide chapters), including 32 choose-two questions and explanations throughout. UK spelling is used; the live exam uses US spelling.
