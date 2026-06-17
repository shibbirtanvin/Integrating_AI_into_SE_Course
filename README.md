# Integrating AI into a Software Engineering Project Course

Teaching materials for bringing AI-assisted development into an existing project-based
software engineering course, without turning AI into a separate topic. Students first
build real features with Agile, XP, and Test-Driven Development and no AI. They then
revisit the same work with an AI IDE, compare the two experiences directly, and reflect
on what changed.

Course: CS 4398 / 5394, Software Project Development (undergraduate and graduate sections)
Author: Shibbir Ahmed, Assistant Professor, Department of Computer Science, Texas State University
Contact: shibbir@txstate.edu

## What is in here

```
xp-tdd-with-ai/
├── README.md                     You are here
├── LICENSE                       Reuse terms (CC BY 4.0)
├── slides/
│   ├── conference-talk.pptx      The conference talk on this approach
│   ├── conference-talk.pdf       PDF export of the talk
│   └── in-class-demo.pdf         The live XP + TDD + Cursor demo deck (signup story)
├── instructions/
│   ├── instructor-guide.md       How to run the demo, the activity, and the survey
│   └── student-quickstart.md     One-page setup and workflow for students
├── assignment/
│   ├── README.md                 Assignment overview and grading
│   ├── story-01-signup.md        The customer story and acceptance criteria
│   ├── cursor-prompts.md         The ten phase-by-phase AI prompts used live
│   └── extra-credit-reflection.md  The follow-up reflection task
└── survey/
    ├── README.md                 How the survey was run
    ├── survey-questions.md        The full question set, ready to copy into a form
    └── results-summary.md         Anonymized aggregate results from one offering
```

## The idea in one paragraph

AI tools are already in students' hands the moment they start coding. Taught as a separate
unit, AI feels disconnected from real engineering. This approach keeps the course intact and
adds a single thin slice of work that students do twice: once by hand to internalize the
discipline, and once with an AI IDE to feel where AI helps and where judgment still has to
come from them. The comparison is the lesson.

## How to use this repository

1. Read `instructions/instructor-guide.md` for the full session plan and timing.
2. Run the live demo from `slides/in-class-demo.pdf` using the prompts in
   `assignment/cursor-prompts.md`.
3. Hand students `instructions/student-quickstart.md` and the story in
   `assignment/story-01-signup.md`, then give them class time to build the same slice.
4. Collect the in-class survey from `survey/survey-questions.md` the same day.
5. Optionally assign `assignment/extra-credit-reflection.md` as a take-home follow-up.

## Adapt it freely

Nothing here is tied to a specific stack. The example uses TypeScript on the backend and a
small frontend form, but students chose their own languages and AI tools (Cursor, Claude Code,
Copilot, Codex, and others). Swap the story, swap the stack, keep the structure: fundamentals
first, then the same work with AI, then a direct comparison.

## License

Released under Creative Commons Attribution 4.0 (see `LICENSE`). You may reuse and adapt these
materials with attribution.
