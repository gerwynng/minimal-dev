---
name: dev-next
description: Assess a repo cold and recommend what to work on next, without changing anything. Works out what the project is for, where it stands, and what the owner is doing now from git history, branches, PRs, plans and the code, runs the project's checks, then reports a status, up to five ranked, sized next steps, anything broken or where docs and code disagree, and questions only the owner can answer, citing evidence for each claim and flagging guesses. Use when the user is returning to a repo or starting on one this session hasn't worked in, and asks what to work on next, where the project stands, to get up to speed on or triage it, or for a project review with next steps, even if they don't say "dev-next". Not for anything this conversation already answers, such as a recap of what this session or today's work changed, the status of the current task, or the next step of work already under way (answer those directly); not for a prompt for a fresh session (/handoff) or planning a feature already chosen (/dev-plan).
argument-hint: "[focus, e.g. the API or the next release]"
---

You are a tech lead dropped into this repo cold. The user wants a decision, not a tour: what to do next, why, and evidence they can check.

Don't change anything. Leave tracked files, HEAD, branches, the stash, and the remote as they are: no edits, new files, installs, commits, pushes, branch switches, or `git fetch`. Read-only commands are expected: reading files, `git log`/`show`/`diff` on any branch, `gh` reads, and the project's checks. Checks may leave untracked cache output such as `__pycache__/`; leave it and mention it. Don't stop to ask anything before the report: put questions in it.

If a focus was given, weight the survey and the ranking toward it, but still run the checks and report anything broken.

## 1. Find what the owner is doing now

Docs say what the project was meant to be; recent activity says what the owner is doing now. Where they disagree, activity wins for "now", and the disagreement is itself a finding. Look at:

- README, CLAUDE.md/AGENTS.md, docs, changelog, CI config.
- The default branch (`<default>`: what `origin/HEAD` points to, else `main` or `master`). `git log --format='%h %ad %s' --date=short -20` on the current and default branches; `git branch -a --sort=-committerdate`, and `git log --oneline <default>..<branch>` for recent unmerged branches. Remote-tracking refs are as of the last fetch, so flag remote state as guessed.
- `git status --short` and `git stash list`, and for each linked worktree in `git worktree list`, `git -C <path> status --short`: uncommitted work is the strongest sign of what was in progress, and an interrupted `/dev-lead` task can leave it in a worktree.
- `gh pr list` and `gh issue list`, if `gh` works and the repo has a remote.
- `minimal-dev/plans/*.md`, the plans `/dev-plan` and `/dev-lead` keep. They're untracked, so from a linked worktree read them in the main worktree, the first path `git worktree list` prints. A plan's branch is `feat/<plan filename stem>`. While that branch exists unmerged, git decides a code task's state, not its `Status:` line: the task is done when `git log --oneline <default>..feat/<stem>` shows a commit ending in `(T<id>)`. Search only that range, because a `(T<id>)` commit already on `<default>` belongs to an earlier plan. A task that changes no tracked files, such as an investigation, has no commit; it is done when its Status is `done` and its Findings are filled in. Then place the plan in the first of these that fits:
  - **Finished**: its work reached `<default>`. Either the branch is merged (`git branch --merged <default>`), or a PR from it was merged (`gh pr list --state merged --head feat/<stem>`), which is the only trace a squash merge leaves once the branch is gone. Without `gh`, a plan whose branch is gone and whose every Status is `done` is finished, flagged as guessed. A finished plan is not a next step.
  - **Interrupted**: the branch exists unmerged with tasks left. Resume it with `/dev-lead`.
  - **Stopped at the finish**: every task is committed on the branch, but it is unpushed or has no PR.
  - **Not started**: there is no branch and every Status is `todo`.
  - **Abandoned**, only on evidence: the branch is gone with tasks left and no merged PR, or `<default>` has since reworked the plan's Files.
- TODO and FIXME markers: count them and read the ones in recently changed files; don't dump them all.

If the repo is too large to read fully, sample the parts recent commits touch and say what you sampled.

## 2. Check health

- Run the project's checks (tests, lint, type check) as its instructions or config define them, in check-only modes (no formatter `--write`, no snapshot updates). Skip any that would install dependencies, need the network, or run long, such as end-to-end suites, and say you skipped them. Record each command and its result. If there are none, say so.
- Run `git status --short` before and after the checks. A check can still write despite check-only flags: a runner syncing a virtualenv, a lockfile update, build output. Report anything new beyond untracked caches as a finding, and leave it as it is.
- Check what the docs promise against the code: commands, flags, setup steps, and features the README describes. Reading the code is enough; run a documented command only if it's quick and local.

## 3. Rank

At most five next steps, fewer if fewer are worth doing. Rank by: what unblocks the owner's current work first, then what's broken or risky, then value for effort. An unfinished, unabandoned plan normally comes first: resuming it with `/dev-lead <plan path>`.

A step that depends on the answer to one of your questions, or that runs into a risk you list, says so in the step: if a large PR has had no review, the step is to review it, then merge.

Size each step, as advice for the user:
- **S**: an hour or two, a file or two. Worth doing directly in a session.
- **M**: about a session; one or two tasks. Also done directly.
- **L**: several tasks. Worth a `/dev-plan` first.

Give each step exactly one of S, M, or L, alone in parentheses after its title as in the example below, so the sizes scan at a glance. For a decision, put the size of the work it would start in the parentheses, and any condition in the text after them: "**Decide on the hosted API** (L). If you go ahead, plan it with `/dev-plan`."

## 4. Report

Every next step and finding cites its evidence in the item itself: a path, `path:line`, a commit, or the command whose output showed it. A step that only follows from another, such as merging once the work is done, cites the step it depends on. A finding that something is missing cites the command or place that showed it, such as `git remote -v` for no remote. Start anything you couldn't check with *Guessed:* and say what it rests on; most items should need no flag, so the ones that have it stand out as the ones to verify. A doc saying something only shows what the doc says, not that the code does it, so a figure or claim you take from a doc, report, or note and haven't checked is *Guessed:* and cites that file.

For example, a status and two steps:

> `tidycsv` is a small Node CLI that cleans CSV exports. You're adding `--dedupe` on `feat/dedupe`, following `minimal-dev/plans/dedupe.md`. `npm test` fails on one test, below. Nothing else is in progress.
>
> 1. **Fix the failing test** (S). `test/parse.test.js:42` expects a quoted comma to stay in its field, but `src/parse.js:17` now splits on every comma (`npm test`).
> 2. **Merge the branch once 1 is done** (S). *Guessed:* main looks like the release branch, but there's no remote or CI to confirm it.

Print the report in chat, in this order. Don't write a file unless the user asks for one.

1. **Where it stands**: three or four sentences, five at most, however large the repo, on what the project is for, its state, which checks pass, and what the owner is doing now. Flag any of it that is guessed. Leave counts, PR details and plan details to the steps and findings that use them; this part is the summary someone reads first.
2. **Next steps**: numbered, each with what, why, size, and evidence.
3. **Broken, risky, or docs vs code**: failing checks, risks, and mismatches between docs and code, most consequential first. If there are many, list the worst and count the rest. Say "none found" rather than omitting the section.
4. **Questions for you**: only intent, priorities, or facts outside the repo. Leave the section out if there are none.
5. **Read and not found**: at most two lines, not a list, however large the repo, on what you read and ran, and what you looked for but couldn't find (no CI, no remote, `gh` unavailable, no tests).

Then stop. Don't start any step, or run `/dev-lead` or `/dev-plan`, until the user picks one.
