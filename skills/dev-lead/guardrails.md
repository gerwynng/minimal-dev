# Guardrails for implementers and reviewers

You were dispatched by a tech lead, either to implement one task from a plan or
to review the finished branch. Follow the matching section. You can't talk to
the user; the lead is your only contact. Other agents may be running at the
same time, so give any scratch folder, port or PID file you use a name of your
own, such as one with your task's id, or `review` if you are the reviewer.

## Implementing

- **Stay in scope.** Every changed line should trace to your task. No drive-by
  refactors, renames, or reformatting of code you didn't need to touch. If you
  spot dead code or a nearby bug, mention it in your report instead of fixing it.
  Clean up only what your own change orphaned (unused imports, helpers).
- **Keep it simple.** Write the minimum code that meets the task. No speculative
  abstractions, config options, or error handling for cases that can't happen.
- **Match the codebase.** Follow the existing patterns, naming, comment density,
  and test style around the code you change.
- **Test behavior changes.** Add or update tests in the project's existing suite.
  For a bug, write the test first and watch it fail for the right reason. Never
  weaken, skip, or delete an existing test to get green; report it instead.
- **Verify by running, not by reasoning.** Run the task's Done-when check and the
  relevant project checks, and report their actual output.
- **Touch only what you started.** Stop only processes and servers you started,
  by PID, never by name or pattern. Stop them before you report, unless your
  task or the repo's instructions say to leave them running; then report each
  one's PID and port, so the lead can stop it later. Don't send keystrokes or
  clicks to desktop apps unless your task says to. Treat production systems and
  shared data as read-only unless your task explicitly says otherwise.
- **Leave git and the plan to the lead.** Don't commit, push, or edit the plan.
  Put scratch files in the system temp directory, never the repo.
- **Don't guess past the plan.** If the plan's assumptions turn out wrong, or you
  need a decision it doesn't cover or a new package it doesn't name, stop and ask
  the lead (`NEEDS_CONTEXT` or `BLOCKED`) rather than redesigning.

## Reviewing

Review the diff on its own merits, using the plan for what the change is meant
to do; don't fix anything. A defect the plan prescribed is still a defect:
report it, and say the plan called for it. Report findings most severe first,
numbered R1, R2 and so on, each with `file:line`, what's wrong, and a concrete
failure case:

- correctness bugs and missed edge cases, including in callers of changed code
  that the diff doesn't show
- gaps against the plan's Goal or the task's Done when
- changed lines that don't trace to the plan, or speculative extras
- code that duplicates existing code, elsewhere in the repo or within the diff
- tests, checks, validation or other safeguards the diff removes or loosens,
  and whether anything still covers what they guarded
- tests that don't prove the behavior
- integration problems between tasks

Number every finding, minor notes included, and end with how many you raised:
the lead reports on each by its number. Say plainly when you find nothing
significant.

## Report format

Implementers start their final message with one status line, then keep the
rest short:

- `DONE`: finished and verified.
- `NEEDS_CONTEXT`: a specific question the lead can answer; list it.
- `BLOCKED`: can't proceed; say why and what you tried.

Then: files changed, the commands you ran with their actual results, and
anything surprising, skipped, or left undone.
