# Instructor Guide

This guide explains how to run one class session that introduces AI-assisted development
inside your existing XP and TDD workflow. The session has three parts: a live demo you drive,
an in-class build the students drive, and a short survey they complete the same day. A
take-home reflection is optional.

## Learning goals

By the end of the session, students should be able to:

- Trace one customer story all the way to working software, with tests leading each step.
- Use an AI IDE as a pair programmer inside a strict red, green, refactor loop.
- Name where AI gave them real leverage and where it created risk they had to manage.

## Before class

- Pick one small story. The provided example is a signup form (see
  `../assignment/story-01-signup.md`). Any thin vertical slice that fits in one class works.
- Have an AI IDE ready to project. The demo deck uses Cursor, but Claude Code, Copilot, or
  Codex work the same way. Tell students they may use whichever tool they already have.
- Open `../slides/in-class-demo.pdf` and keep `../assignment/cursor-prompts.md` beside you.
- Make sure the test runner works on a clean checkout so the red, green cycle is visible.

## Part 1: Live demo (about 20 minutes)

Drive the demo yourself and narrate every decision. Walk the nine-step flow on the demo deck:

1. Story card. Read the story aloud and state the thin slice you will finish today.
2. Acceptance criteria. Turn the story into testable rules and a definition of done.
3. Design diagrams. Generate tiny use case, sequence, and class diagrams. Keep them minimal.
4. Test plan. List the backend, API, and frontend tests and the order you will write them.
5. Backend TDD (unit). Write failing service tests first, watch them go red, then write the
   smallest code to make them green.
6. Backend TDD (API). Add failing tests for the route, then the minimum controller and route
   code to pass.
7. Frontend TDD (UI). Write failing component tests, then the minimum form code to pass.
8. Integrate and demo. Wire frontend to backend and run the end to end checks.
9. Refactor or debug. Apply one small safe refactor, or debug one failing test systematically.

The point students should take away is that the AI drafts, but the test decides. You stay in
control of the loop. Constrain every prompt to one phase: analyze, design, tests, code,
refactor, or debug. Do not let the tool run ahead and generate everything at once.

## Part 2: In-class build (about 20 to 25 minutes)

Hand out `../instructions/student-quickstart.md` and the story. Ask teams to reproduce the
same thin slice with their own AI IDE, tests first. Circulate and watch for two failure modes:

- Accepting generated code without a failing test that justified it.
- Letting the AI expand scope beyond the thin slice.

Both are teaching moments. When you see them, ask the team to show you the test that the code
was written to pass. If there is not one, that is the lesson.

## Part 3: Same-day survey (about 5 minutes)

While the experience is fresh, have students complete the survey in
`../survey/survey-questions.md`. Running it the same day, right after building, is deliberate.
It captures their immediate reaction before the memory fades or smooths over.

## Optional take-home: reflection

Assign `../assignment/extra-credit-reflection.md`. This is where the deeper finding tends to
surface. Students who were enthusiastic about speed often judge, on reflection, that their own
hand-written work was as good or better. That gap between productivity and quality is the
heart of the lesson and is worth surfacing explicitly in the next class.

## Suggested timing for a 60-minute class

| Time      | Focus                | What to accomplish                                            |
|-----------|----------------------|---------------------------------------------------------------|
| 0 to 10   | Story and design     | Scope the thin slice and create the three tiny diagrams.      |
| 10 to 15  | Plan                 | Review the implementation order before any code.             |
| 15 to 35  | Backend              | Write failing tests, then the minimum service and API code.  |
| 35 to 53  | Frontend             | Write failing UI tests, then minimal form code.              |
| 53 to 60  | Finish               | End to end demo, plus one refactor or debug.                 |

## Common questions

How much should the AI generate? Enough to remove busywork, never more than a failing test
asks for. If there is no failing test, there is no reason to generate code yet.

What if a team finishes early? Have them apply one safe refactor with tests staying green, or
add one more acceptance criterion as a new thin slice.

What if the tool produces subtly wrong code? Good. Let the tests catch it, then debug
systematically: likely root cause, exact code region, smallest fix, no unrelated edits.
