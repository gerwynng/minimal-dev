# Changelog

Notable changes to the skills, newest first. Versions follow
[Semantic Versioning](https://semver.org/):

- **Major:** renames or removes a skill, setting or file path, so existing
  setups break.
- **Minor:** adds a skill or setting, or new behaviour to a skill.
- **Patch:** fixes that need no action from users.

Until 1.0.0, a breaking change bumps the minor version, not the major.

## Unreleased

## 0.3.1 - 2026-12-27

- `/dev-plan` saves the plan before it starts the reviewer, so that a blocked save
  no longer wastes a review.

## 0.3.0 - 2026-12-27

- `/dev-lead` no longer reviews code: the lead checks each task only against the
  plan and the project's checks, and nobody reviews the finished branch.
  `reviewer` in the settings now picks only the model that reviews the plan.
- `/dev-plan` now has the approved plan built. It recommends a new session, with
  the commands to paste, so that the build starts without everything planning
  has read. "Go ahead" builds it in the same session: through `/dev-lead` if any
  task is on another model than your session's, otherwise directly. "Build it
  here" always builds directly, on your session's model.
- `/dev-plan` is now for work you want to approve before it is built. Claude is
  told to start it when you describe a large feature and ask how it would be
  built, even if you don't say "plan".
- `/dev-plan` gives the plan in the reply, with no file and no review, when the
  change is one task, follows what the code already does and is easy to undo. Ask
  for a plan file or a review to get both.
- A plan leaves out sections that have nothing to say, and its reviewer looks for
  what the plan overlooks, without nitpicks.
- `/dev-lead` still builds each task on the model the plan gives it, but one
  subagent now builds neighboring tasks on the same model. Ask it to run tasks
  in parallel to get one subagent per task, as before.
- Given a feature instead of a plan, `/dev-lead` builds every task on Opus and no
  longer picks a model per task, unless you ask for other models or parallel
  tasks, or set `developers`.
- Apart from a plan that `/dev-plan` hands over, Claude is told to start
  `/dev-lead` on its own only when you ask for subagents, a tech lead or a run to
  be resumed.
- `/dev-next` suggests asking Claude to finish an unfinished plan, and
  `/dev-lead` only when an interrupted task left partial work in a worktree.
- `/dev-doc-review` starts its report with what is left for you, or says that you
  can stop there, and keeps it to about 150 words. If its fixes rewrote a
  conclusion, the same reviewer checks them once.

## 0.2.0 - 2026-12-22

- `/dev-handoff compact` prints a one-line `/compact` note, not a full prompt,
  for when you are about to compact the session.
- `/dev-handoff` leaves mistakes the session has already corrected out of the
  full prompt.

## 0.1.0 - 2026-12-19

- First public release, with six skills: `/dev-next`, `/dev-plan`,
  `/dev-lead`, `/dev-handoff`, `/dev-doc-review` and `/dev-prune`.
- Installs as a Claude Code plugin from its own marketplace:
  `/plugin install minimal-dev --marketplace gerwynng/minimal-dev`.
