# <Feature title>

## Goal

What changes for the user or system, in 2-4 sentences.

**Non-goals:** what's deliberately out of scope, so reviewers can spot creep.

## Decisions

Choices made and why (approach, libraries, data shapes). One line each for
rejected alternatives.

## Assumptions

Things believed true about the code or requirements that the plan depends on.
Note any open question the user should confirm before approval. Answered
questions move to Decisions.

## Checks

Commands that must pass at the end, e.g. `npm run check`, `uv run pytest`.

## Tasks

Unless `/dev-lead` is running this plan: build on the branch
`feat/<this file's name without .md>`, commit each task on its own with `(T<n>)`
at the end of the subject, then set its Status to `done`. `/dev-next` and
`/dev-lead` find the progress that way.

### T1: <short name>

- **Status:** todo | done
- **Model:** haiku | sonnet | opus
- **Depends on:** none | T<n>, ...
- **Files:** exact paths created or modified
- **Do:** what to build, pointing at existing code to mirror (`path:line`)
- **Done when:** a runnable check that proves it works (a named test passing,
  a command and its expected output)
- **Findings:** investigation tasks only; the answer goes here

### T2: ...

## Risks

What's most likely to break an assumption, and what to do if it does.

## Review notes

Reviewer points applied, and points rejected with why.
