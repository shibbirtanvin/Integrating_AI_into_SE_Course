# Phase-by-Phase AI Prompts

These are the prompts used in the live demo, in order. They work in Cursor, Claude Code,
Copilot, or any chat-driven AI IDE. The key habit is that each prompt is scoped to a single
phase. You tell the tool what phase you are in, what to cover, and what not to do yet. Replace
the file paths with your own.

## Part 1: Analyze, design, and plan

### 1. Story analysis

```
Read @docs/stories/STORY-01-signup.md
Extract the smallest vertical slice we can finish in one class.
Do not write code yet.
Return:
1. story summary
2. acceptance criteria
3. backend tasks
4. frontend tasks
```

### 2. Minimal design

```
Using @docs/stories/STORY-01-signup.md, generate minimal Mermaid content for:
1. use case diagram
2. sequence diagram
3. class diagram
Keep them tiny and relevant to this story only.
Do not generate code.
```

### 3. Implementation plan

```
Create a minimal implementation plan for STORY-01 signup.
Constraints:
- strict TDD
- backend first
- frontend second
- no extra features
- finishable in one class
```

## Part 2: Backend first

### 4. Backend tests first

```
Write the smallest failing tests for @backend/src/services/AuthService.ts
Cover only:
- valid signup
- invalid email
- password too short
- confirm password mismatch
- duplicate email
Do not implement production code yet.
```

### 5. Backend implementation

```
Implement only enough production code to make the current failing AuthService tests pass.
Constraints:
- keep code minimal
- no login
- no JWT
- no email verification
```

### 6. API layer

```
Add the smallest API-level tests for POST /api/signup.
Cover success, validation failure, and duplicate email.
Then implement the minimum controller and route behavior needed to pass.
```

## Part 3: Frontend after the backend slice works

### 7. Frontend tests first

```
Write the smallest failing frontend tests for @frontend/src/components/SignupForm.tsx
Cover only:
- renders email, password, confirm password
- invalid email validation
- short password validation
- confirm password mismatch
- valid submit
- duplicate-email error
Do not implement the component yet.
```

### 8. Frontend implementation

```
Implement only enough SignupForm and SignupPage code to make the current frontend tests pass.
Constraints:
- minimal styling
- simple form state
- inline error messages
- success message on successful signup
```

Keep the UI plain. The goal is to show traceability from story to tests to code, not to spend
time on styling.

## Part 4: Finish, then refactor or debug

### 9. End to end check

```
Review whether the frontend and backend are correctly wired together.
If anything small is missing for a basic end to end demo, make only the smallest necessary edits.
```

### 10. Refactor or debug

Choose one, depending on whether your tests are green.

If everything is green:

```
All tests are green.
Suggest one small safe refactor and apply only that refactor.
```

If a test is failing after a change:

```
A signup test is failing after a recent change.
Debug systematically:
1. likely root cause
2. exact code region
3. smallest fix
4. no unrelated edits
```
