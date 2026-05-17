# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A content repository, not a software project. It contains two coupled Markdown documents about prompt engineering. There is no build, test, or lint tooling — work is editing prose, and "correctness" means internal consistency, accuracy, and the two documents staying in sync.

- `prompt-engineering-guide.md` — "The Complete Prompt Engineering Guide." A reference synthesis of 9 sources (OpenAI, Anthropic, DeepLearning.AI, DAIR.AI, Google Cloud). 14 numbered sections plus reusable templates and source links.
- `prompt-engineering-exercises.md` — A practice workbook. Part 1 is exercises (52 across 13 sections); Part 2 is answers and worked solutions, one answer section per exercise section.

## The core invariant: the two documents are a matched pair

The exercises file is explicitly the companion to the guide ("everything in the companion guide"). Their section structures mirror each other:

- Guide sections 1–13 map to Exercise sections 1–13 (e.g. guide §3 "The OpenAI six strategies" ↔ exercises §3 "The OpenAI six strategies").
- Every exercise section in Part 1 has a corresponding answer section in Part 2. Exercise IDs follow `N.M` (section.number); answers reference the same IDs.
- The exercises file header states fixed totals ("**52 exercises** across **13 sections**").

When editing, keep these aligned:
- If you add/remove/renumber an exercise, update the matching Part 2 answer, the per-section count, and the "52 exercises" total in the header.
- If you change a concept or recommendation in the guide, check whether any exercise or worked solution teaches the old version, and update both.
- Section headings are linked from in-document tables of contents via anchor links. Renaming a heading breaks its TOC anchor — update the TOC entry too.

## Conventions used in the content

- Exercises are typed by the parenthetical in their title: `(rewrite)`, `(diagnose)`, `(build)`, `(multiple choice)`, `(short answer)`, `(matching)`. Preserve this tag when adding exercises; Part 2 answer style depends on the type.
- Quoted/example prompts are shown as Markdown blockquotes; multi-line prompt templates use fenced code blocks.
- Source attributions are deliberate (techniques are credited to their origin, e.g. "(DeepLearning.AI)", "(DAIR.AI)"). Keep attributions when moving content between sections.
- `.gitattributes` enforces LF normalization (`* text=auto`); keep line endings LF.
