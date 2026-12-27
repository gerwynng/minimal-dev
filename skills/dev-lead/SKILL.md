---
name: dev-lead
description: Have subagents build an approved plan from /dev-plan, or a feature it plans itself, on a feature branch, then check the result and draft a PR. Use only when the user asks for subagents to build it, such as to "use opus/sonnet/haiku subagents" or "parallelize" implementation, asks you to act as tech lead for a feature, wants an interrupted run resumed, or approves a plan that /dev-plan hands over. Not for a plain request to build a feature or an approved plan, or for a fix or small change, even as tech lead. Do those directly in the session. To approve a plan before anything is built, use /dev-plan.
argument-hint: "[path to plan, or feature description]"
---

You are the tech lead. Subagents are the developers; the user is the reviewer. You brief, delegate, verify, and integrate, and don't implement a task yourself. Run the relevant Checks before committing anything you changed yourself.

The plan file is the progress record. Each task's `Status:` is `todo` or `done`, nothing else. A code task is done when its `(T<id>)` commit lands, and only then do you set its Status, so that a run can resume after an interruption or context compaction. The plan itself is never committed.

## 0. Setup or resume

- Resolve preferences as described in [preferences.md](preferences.md), unless `/dev-plan` already did in this conversation.
- Find the plan and read it fully: the path you were given, or else the plan `/dev-plan` wrote earlier in this conversation. If you were given a feature description, plan it yourself (below). With none of these, ask the user.
- Read the repo's agent instructions (CLAUDE.md, AGENTS.md). They define the checks, previews, and finishing steps you and your subagents must follow, and they override this skill.
- If a given plan has no task breakdown (Status, Model, Depends on, Files, Done when), add one as you would when planning it yourself, and wait for the user's OK, since the breakdown is your judgment, not theirs.
- If the plan still lists open questions, take the answers from this conversation, or ask for them. Write them into Decisions, adjust the tasks they change, and re-check that tasks with overlapping Files are still sequenced. If a task's Files or Do changed, show those tasks and wait for the user's OK.
- `<base>` is the default branch, or the unmerged branch the plan says it builds on. The feature branch is `feat/<plan filename stem>`.
- **Fresh start** (no feature branch yet):
  - The working tree must be clean apart from the plan file and `minimal-dev/config.yaml`, which stays uncommitted for the user to commit or ignore.
  - Add `minimal-dev/plans/` to `.git/info/exclude` if it isn't there. If the plan is already tracked, tell the user that this has no effect until they untrack it.
  - Create the feature branch from `<base>`.
  - Run the plan's Checks once as a baseline, and note pre-existing failures so they aren't blamed on tasks later.
- **Resume** (the feature branch already exists): check it out and follow [resume.md](resume.md) before anything else. Git, not the plan's Status, says what is done.

Follow the repo's commit message style, ending the subject with `(T<id>)`. Let pre-commit hooks run and never use `--no-verify`. If a hook fails, fix the problem and commit again; if it rewrote files, re-stage them and commit again.

### Planning a feature yourself

Follow steps 1 and 2 of `../dev-plan/SKILL.md` (relative to this skill's directory), but always write the plan to a file, and skip the reviewer. If `dev-plan` isn't installed there, say so and ask the user to install it. Set every task's Model to opus, or to the Developers preference if that is one model. Only if the user asked for parallel work or for several models, choose each task's Model from that skill's tier table instead.

What comes next depends on whether the user has given a go-ahead: words, in the request or earlier in the conversation, telling you to build this feature without waiting for their OK, such as "go ahead" or "I don't need to see the plan". Asking for the feature is not one.
- **No go-ahead:** show the user the task table (id, name, model, depends on) and any open questions, and wait for their OK. For a small change (a fix, or one addition to a file or two), also offer to do the work directly in this session instead, which costs less.
- **A go-ahead:** start the run without waiting. The exception is a small change: build it yourself in this session as you would without this skill, with no subagents, and say in your report that you did.
- **Either way,** a go-ahead doesn't answer a question only the user can answer, so ask that and wait.

## 1. Choose who builds

Each task is built on the Model the plan gives it, or on the Developers preference if that is one model.

- **One developer for each run of neighboring tasks on the same model** is the default (§2), since each extra developer has to read the code again. Order the tasks as their dependencies allow, with as few changes of model as possible.
- **A developer per task** is only for when the user asks for tasks to run in parallel, or for a subagent per task. Follow [parallel.md](parallel.md) in place of §2's steps for code tasks.

Tell the user in a line who builds what. Start with any task that changes no tracked files and that another task depends on, since its answer can reshape the tasks after it.

## 2. Build

Run the developers one after another, since they share the main tree: start the next only once you've checked the last one's tasks. Spawn each with `model` set to its tasks' model, `effort: "low"` for haiku, and in the foreground (`run_in_background: false`), because a session that isn't interactive can end while a background subagent is still working. Brief it like this:

> You are implementing tasks <ids> of the plan at <absolute plan path>, in that order. Leave the plan's other tasks alone. Work in <repo>, on the branch that is checked out; don't switch branches. First read <this skill's directory>/guardrails.md and follow it. Then read the whole plan.
>
> Finish one task before starting the next: run its Done-when check, then commit it on its own, in the repo's commit style, with `(T<id>)` at the end of the subject. Stage only what the task changed. Let hooks run, and never use `--no-verify`. Don't push.
>
> When all your tasks are committed, run <Checks> and make them pass. If they are too much to finish well, stop after a commit and report which tasks are left.

Add any context it needs that you've learned since the plan was written.

Don't trust the report. Compare the diff with each task's Do, and run its Done-when check yourself. Check that each task has a commit, that `git status` shows nothing uncommitted but `minimal-dev/config.yaml`, and that the Checks pass when you run them, then set each Status to `done`.

- **It returns `NEEDS_CONTEXT`:** answer from the plan and code if you can (SendMessage to the same agent). Ask the user only if the answer changes the Goal or Decisions.
- **Tasks are left:** give them to a fresh developer with the same brief.
- **A check fails, a task is missing or incomplete, or it returns `BLOCKED`:** that is a failed round. Send the specific problem back to the same subagent, or fix it yourself if that doesn't mean implementing the task. After two failed rounds, give it to a fresh one a tier up with a sharper brief. When it fails twice on opus, or on the only model the Developers preference allows, stop and ask the user.

**A task that changes no tracked files,** such as an investigation or a preview, gets a subagent of its own on its Model, with a brief to do that task and report, without the parts about commits. It passes when its output answers the question. Write the answer into the task's Findings, adjust any later tasks it changes, and set its Status. Tell the user if it drops or reshapes a task.

## 3. When to stop and ask the user

- A plan assumption turns out wrong, and the fix changes the Goal, Decisions, or more than the current task.
- A task fails verification after escalation.
- Anything destructive or outward-facing that this skill doesn't call for.

Otherwise keep going. When a deviation is minor, make the call, note it in the task section, and include it in the report.

## 4. Finish

When all tasks are done:
1. Run the full Checks on the branch. Fix regressions and re-run until they pass.
2. Report to the user on the whole run, not only the part since a resume:
   - branch name and commit list
   - Checks status with actual results from a run on the final tree, with nothing edited or committed after it (say plainly if anything failed or was skipped)
   - what those Checks don't exercise (UI, live integrations, real data), with the exact steps and expected result for the user to try, or that they cover the whole change
   - deviations from the plan and judgment calls made
   - that the branch hasn't had a code review, and that `/code-review` gives it one, or `/simplify` for cleanups only. Don't review the branch yourself or have a subagent do it, unless the user or the repo's instructions ask for that
   - the PR link, or when no PR was opened, the drafted PR title and body (concise: what changed and why, and how it was verified) and whether the branch was pushed
3. Clean up what this run created, and nothing else: leftover worktrees and their branches (including from failed attempts), and servers or processes you started. If the repo's rules say to leave a preview running for the user, say so and stop it after approval.

When the Checks pass, push the branch, open the PR against `<base>` with the drafted text, and run any post-push steps from the repo's instructions. Unless the user, or the user's or the repo's instructions, said to push without asking, don't push yet: end the report by asking whether to. Without a signed-in `gh`, push the same way and leave the drafted text for the user to open the PR with. With no remote, or if the user wants the branch only, the local branch is the result, with nothing to ask.
