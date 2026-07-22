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

One row per question, with a header row naming the columns. Column order doesn't matter (columns are matched by header name), but the natural order is:

| Column | Required | Notes |
|---|---|---|
| `id` | no | Stable id, used to track which questions you've seen |
| `module` | yes | Number or name; used for grouping and filtering |
| `module_name` | no | Friendly module label shown in the UI |
| `question` | yes | The question text |
| `a`–`d` | yes | Answer options |
| `e`, `f` | no | Optional 5th/6th options — leave empty for 4-option questions |
| `correct` | yes | One letter `A`–`F`, or two letters (e.g. `BD`) for choose-two |
| `explanation` | no | Shown after answering and in the review |

### Example

```csv
id,module,module_name,question,a,b,c,d,e,f,correct,explanation
1,1,Basics,What is 2 + 2?,3,4,5,6,,,B,Two plus two is four.
2,1,Basics,Which TWO are even numbers? (Choose 2),2,3,4,5,7,9,AC,Two and four are even; the rest are odd.
```

Notes for authors:

- Wrap a field in double quotes if it contains a comma (`"Deterrent, preventive"`); standard spreadsheet CSV export does this automatically.
- The stored `correct` letters refer to the CSV columns — the app shuffles the on-screen order every time, so you don't need to vary the position yourself.
- For choose-two questions, end the question text with `(Choose 2)` so players know to pick two.

A ready-made blank template can be downloaded from the app's load screen, or just edit `secplus-questions.csv` as a reference.

## Included sample set: CompTIA Security+ (SY0-701)

`secplus-questions.csv` is a ready-made bank of 500 questions across 17 modules aligned to the CompTIA Security+ SY0-701 objectives (module structure follows the Sybex study guide chapters), including 32 choose-two questions and explanations throughout. UK spelling is used; the live exam uses US spelling.
