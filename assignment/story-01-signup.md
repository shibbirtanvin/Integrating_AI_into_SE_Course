# STORY-01: Signup

## Story

As a user, I want to sign up for the web application so that I can create an account and log
in later.

Thin slice for class: email, password, and confirm password, with validation, a duplicate
check, password hashing, and success or error feedback in the UI.

## In scope

- A signup form with email, password, and confirm password fields.
- A backend endpoint, POST /api/signup.
- Validation on both the client and the server.
- A duplicate email check and password hashing.
- Success or error feedback in the UI.

## Acceptance criteria

1. Email must be valid.
2. Password must be at least 8 characters.
3. Confirm password must match password.
4. A duplicate email is rejected.
5. A successful signup stores the user with a hashed password.
6. The UI shows success or error feedback.

## Out of scope

- Login.
- Email verification.
- Forgot password.
- OAuth.
- CAPTCHA.
- Fancy styling.

## Definition of done

Tests pass, the feature meets the acceptance criteria, and the story is demoable end to end.

## Suggested test list

Backend service (unit):

- valid signup
- invalid email
- password too short
- confirm password mismatch
- duplicate email

API layer:

- success
- validation failure
- duplicate email

Frontend component:

- renders email, password, and confirm password fields
- invalid email validation
- short password validation
- confirm password mismatch
- valid submit
- duplicate email error
