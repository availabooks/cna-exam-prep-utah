# AI instructions for CNA Exam Prep - Utah

This file is for AI assistants working on this book only. The platform's general rules for writing chapters are in `tools/system-files/authoring-chapters.md` in the monorepo (also published at https://availabooks-system.pages.dev/authoring-chapters.md), and they apply here too. Where this file and that one disagree, this file wins for this book.

This file and `CLAUDE.md` are not published. The build reads only `chapters/`, `assessments/` and `images/`.

## Tools

If the `availabooks` command is installed (`tools/author/cli` in the monorepo), use it to work on this book from a terminal. Run `availabooks agent-guide` first: it explains the whole workflow (checking, local preview, staging, publishing). `availabooks guide` has the chapter conventions, `availabooks --help` lists every command, and `--json` gives machine-readable output.

## About this book

*CNA Exam Prep - Utah* (no subtitle) prepares new learners to pass the **knowledge part** of the Utah Certified Nurse Assistant exam. It does not cover the hands-on skills test, so it describes procedures only as far as the knowledge test asks about them (principles, safety, what to observe and report), not as step-by-step skills checklists.

The author teaches it in a 14-week semester course. There are no midterm weeks: chapter N is week N. Chapters 1–13 are the teaching chapters, and chapter 14 is a final review and test-day chapter.

Readers are new learners, many in high school or starting a career: plain language, short sentences, about a 9th–10th grade reading level, addressed as "you", with every medical term defined the first time.

## How to treat AI in the book

Every chapter ends with one whole-chapter RECAP (`::: {.recap #<chapter-id>-recap}` with no `scope`), placed after the last teaching section, and the chapter's front matter imports `recap`. The chapter 14 RECAP works as a final spoken practice exam. AI is not otherwise a topic, sidebar, or exercise in the book. When a chapter is written in full, rewrite its RECAP `focus` from the finished chapter text, but never change the block's id.

## Conventions

- **Terms.** The worker is a "nurse assistant" or "CNA". The person cared for is a "resident" by default (long-term care); hospitals say "patient" and home care says "client". Use person-first language ("a resident with dementia").
- **Chapter structure.** Front matter importing `recap`; a Learning Objectives box; a short opening; the teaching `##` sections; the RECAP; then `## Practice Questions` (10 knowledge-test-style multiple-choice questions, A–D, one best answer, scenario-based where possible) followed by `### Answers` with a short explanation for each. Chapter 14 has 25 questions spanning the whole book.
- **Boxes.** Key terms in `.term` boxes; safety warnings in `.caution`; `.tip` boxes starting with "**Exam tip:**" for how the knowledge test tends to ask about a topic.
- **Scope of practice.** Nurse assistants observe and report; they don't diagnose, give medications, or act outside the care plan. Where practice varies, say "follow your facility's policy and the care plan". The safest, most resident-centered answer, often "report to the nurse", is the book's recurring theme.
- **Utah facts.** State a Utah-specific rule or number (from the Utah Nursing Assistant Registry, UNAR) only when it's checked against a current official source and footnoted; otherwise point readers to UNAR's current candidate handbook.
- **Examples.** Short scenarios with fictional residents ("Mrs. Alvarez"). No real people.
- **Sources.** Footnotes only for sources actually checked. No images yet.
