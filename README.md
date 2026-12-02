# THE EXECUTIVE BRAIN

**An Evidence-Based Encyclopedia of Cognitive Development**

A self-contained, student-friendly textbook and practical training manual on attention, self-control, working memory, reasoning, emotional regulation, and the habits and health foundations that support them.

> **Project status:** Manuscript in development. The contents page and progress log are the source of truth for the writing sequence.

## Start here

- [Book contents and chapter map](BOOK/CONTENTS.md)
- [Front matter and how to use this book](BOOK/manuscript/00-front-matter.md)
- [Eight-week training curriculum](CURRICULUM/eight-week-programme.md)
- [Scientific reference register](RESEARCH/references.md)
- [Writing progress log](PROGRESS/writing-log.md)

## Repository structure

- `BOOK/manuscript/` — publication manuscript, one substantial Markdown file per chapter.
- `CURRICULUM/` — the complete eight-week, day-by-day training programme, schedules, and learner worksheets.
- `RESEARCH/` — verified references, evidence notes, and fact-check records.
- `PROGRESS/` — writing ledger, completion status, and editorial checklist.
- `FINAL-EDITION/` — consolidated and edited release files after the manuscript is complete.

## Writing and storage workflow

Each scheduled writing session should:

1. Read this README, `BOOK/CONTENTS.md`, and `PROGRESS/writing-log.md` before drafting.
2. Identify the precise next incomplete subsection. Do not repeat completed chapters.
3. Write a substantial, publication-quality manuscript installment as Markdown in the appropriate file under `BOOK/manuscript/`. Use sequential filenames such as `01-introduction-and-how-the-brain-works.md`, `02-executive-functions.md`, and so on.
4. Put the full eight-week daily exercise plan and printable learner materials in `CURRICULUM/`; link to them from the relevant chapters.
5. Verify every scientific reference before adding it to `RESEARCH/references.md`. Never invent bibliographic details, statistics, quotations, DOI links, or URLs. Distinguish established evidence, emerging findings, mixed evidence, and unsupported claims.
6. Update the contents page and progress log in the same writing session.
7. Commit the completed changes to the default branch `main` with a descriptive commit message. Fetch the current file and its SHA before updating an existing file. Never overwrite newer work based on a stale copy.
8. If GitHub access or a write fails, report the exact blocker and preserve the draft in the scheduled run output; never claim that content was committed unless GitHub confirms it.

## Editorial standards

- Write for an intelligent beginner; explain every technical term before relying on it.
- Be comprehensive, accurate, practical, and self-contained. The reader should not need another book, website, app, or course to complete the exercises.
- Include exercise purpose, materials, exact steps, time, progression, worked examples, scoring, common errors, adaptations, and solutions.
- Include diagnostic and weekly assessments, answer keys, a glossary, case studies, troubleshooting, safety guidance, and a maintenance plan after week eight.
- Avoid claims that a particular exercise selectively activates the entire prefrontal cortex, guarantees intelligence gains, or produces dramatic brain changes.
- Do not recommend sleep restriction, extreme training, unproven supplements, or unsupervised brain stimulation.
- Include complete bibliographic details and DOI or stable URLs where verifiable.

## Publication note

This repository is currently public. Do not place private, identifying, medical, or other sensitive personal information in the manuscript or commit history.
