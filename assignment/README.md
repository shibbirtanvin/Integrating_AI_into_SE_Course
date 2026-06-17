# Assignment: Build One Signup Story with XP in an AI IDE

You will implement one customer story end to end, with tests leading every step, using an AI
IDE as a pair programmer. The work should be finishable in a single class session. The
emphasis is traceability: every test, every line of code, and every tiny diagram should trace
back to the story card.

## Files in this folder

- `story-01-signup.md` is the customer story, acceptance criteria, and scope.
- `cursor-prompts.md` is the set of phase-by-phase prompts used in the live demo.
- `extra-credit-reflection.md` is an optional take-home follow-up.

## What to do

1. Read the story and extract the smallest vertical slice you can finish in class.
2. Turn the story into acceptance criteria and a short test plan.
3. Generate minimal design diagrams (use case, sequence, class). Keep them tiny.
4. Work backend first, strictly test-driven: failing test, minimum code, refactor.
5. Add the API layer the same way.
6. Build the frontend the same way, last.
7. Wire it together and run an end to end demo.
8. Apply one small safe refactor, or debug one failing test systematically.

## Constraints

- Strict TDD. No production code without a failing test.
- Thin slice only. Login, email verification, forgot password, OAuth, CAPTCHA, and styling are
  all out of scope.
- You own every line. If you cannot explain it, do not keep it.

## What to submit

Compress your code, design documents, and tests into a ZIP file and upload it, or share a link
to a GitHub repository. Then complete the same-day survey.

## How it is graded

This is a participation and process assignment, not a polish contest. A complete submission:

- Demonstrates the red, green, refactor loop in the test history or commit history.
- Meets the acceptance criteria in `story-01-signup.md`.
- Is demoable end to end against the demo checklist.
- Includes the three minimal diagrams.
- Stays within scope.

Working software that traces cleanly back to the story earns full credit. A large, polished,
but untraceable pile of generated code does not.
