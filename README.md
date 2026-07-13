# Quiz Studio

A single-file, dependency-free quiz & exam engine. Paste your questions, study, and track your progress — everything runs in one `.html` file with no build step and no server. Just open it in a browser.

## Features

- **Paste-to-quiz** — drop plain-text questions in and go
- **Practice & Exam modes** — instant feedback, or a timed run with a pass/fail verdict
- **Rich question types** — single-answer, multi-select (select all that apply), True/False, up to 8 options
- **Topic tags & analytics** — `[Topic]` tags power a per-topic mastery breakdown
- **History** — every attempt saved locally, with a score-over-time chart
- **Retry wrong only**, per-question **explanations**, and **flag for review**
- **Keyboard shortcuts** — `1–8` / `A–H` to answer, `F` to flag, arrows to navigate
- **Export & share** — download results as JSON, print to PDF, or share a quiz via link
- **Dark / light theme**, auto-save & resume, confetti, optional sound — all offline

## Usage

Open `QUIZ-MAKER.HTML` in any modern browser and paste questions in this format:

```
1. [Biology] What is the powerhouse of the cell?
A. Nucleus
B. Mitochondria ✓
C. Ribosome
D. Golgi

2. Select all prime numbers.
A. 2 ✓
B. 4
C. 5 ✓
D. 9
Explanation: 2 and 5 are prime.
```

- Mark the correct answer(s) with a trailing `✓` (or `*`). Mark more than one for multi-select.
- Optional `[Topic]` prefix feeds the analytics breakdown.
- Optional `Explanation:` line shows on review.

Everything is stored in your browser's `localStorage` — nothing leaves your machine.
