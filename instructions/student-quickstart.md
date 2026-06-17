# Student Quickstart

You are going to take one small customer story all the way to working software in a single
class, with tests leading every step, using an AI IDE as a pair programmer. The goal is not
to ship something fancy. The goal is to show traceability from story to tests to code.

## What you need

- An AI IDE of your choice. Cursor, Claude Code, GitHub Copilot, Codex, or similar are all fine.
- A language and test runner you are comfortable with. The example uses TypeScript with a
  Jest-style runner, but use whatever your team knows.
- The story in `../assignment/story-01-signup.md`.

## The loop you will repeat

1. Red. Write a small failing test for the next behavior. Run it and watch it fail.
2. Green. Ask the AI for the smallest code that makes that test pass. Run the tests.
3. Refactor. Improve the code with the tests staying green.

Repeat the loop for each acceptance criterion. Keep each prompt scoped to one phase only.

## Rules that keep this honest

- No production code without a failing test that asked for it.
- Keep the slice thin. Do not let the AI add login, OAuth, styling, or anything out of scope.
- You own every line. If you cannot explain a generated line, do not keep it.
- The test decides, not the tool. If a test is red, the work is not done.

## Suggested prompt pattern

Constrain the AI by phase. The prompts in `../assignment/cursor-prompts.md` show the exact
wording used in the demo. The shape is always the same: tell it what phase you are in, what to
cover, and what not to do yet. For example, when writing tests, end with "do not implement
production code yet."

## What to hand in

- Your code, tests, and the tiny design diagrams, zipped, or a link to a GitHub repository.
- The same-day survey, completed honestly.

## Demo checklist

Before you call it done, be able to show:

- The signup page opening.
- Invalid email feedback.
- Short password feedback.
- Password mismatch feedback.
- A successful signup.
- A duplicate email being rejected.
- Backend and frontend tests passing.
