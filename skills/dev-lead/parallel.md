# One developer per task

This replaces the steps for code tasks in §2 of [SKILL.md](SKILL.md). What §2
says about `NEEDS_CONTEXT`, failed rounds and tasks that change no tracked files
still applies.

## Schedule

Dispatch each task as soon as its dependencies are done, without waiting for unrelated tasks to finish. Tell the user the order in a few lines before starting. Subagents name their own scratch folders, ports and PID files apart (guardrails.md); do the same with any you use yourself.

A code task runs in the main tree only when no other code task is running; otherwise it gets `isolation: "worktree"`. Never commit while a subagent is editing the main tree: if a worktree task finishes first, verify it, but integrate and commit it only after the main-tree task has been committed. Read-only tasks never need a worktree. Before the first worktree task, add `.claude/worktrees/` to `.git/info/exclude` if it isn't there, or the worktrees show as untracked in the main tree and can be staged with a task.

## Brief and dispatch

For each task, spawn a subagent with `model` set to the task's Model, limited by the Developers preference. Pass `effort: "low"` for haiku tasks. Escalate only after a failure, not "to be safe". When several tasks become ready at once, spawn them in the same turn, one Agent call per task. The brief:

> You are implementing task <id> of the plan at <absolute plan path in the main tree; it's untracked, so a worktree doesn't have it>. Work only in your current working directory (it may be a worktree of <repo>); don't switch branches or cd elsewhere. First read <this skill's directory>/guardrails.md and follow it. Then read the plan's Goal, Decisions and Assumptions, and your task section.
>
> Task: <paste the task section verbatim>
>
> Run <relevant checks> and make them pass.

For a worktree task, add this after the brief's first paragraph, with the feature branch's current commit (`git rev-parse HEAD`) filled in:

> If your working directory is inside `.claude/worktrees/`, it may have been created from the remote default branch, not from the feature branch. Before you read or change anything in it, run `git switch --detach <commit>` so you start from the tasks already done; this is the one exception to not switching branches. It's a fresh checkout with no installed dependencies or build output, so set it up as the repo's instructions say before running the checks. If your working directory is anywhere else, skip this paragraph and don't run that command.

Add any context the task needs that you've learned since the plan was written, such as an interface an earlier task produced or partial work in the tree. Leave out the history of other tasks.

## Verify every task

Don't trust the report. Check that the diff does what the task's Do says and nothing else, and run its Done-when check and the relevant Checks yourself. If the task needed a file outside its Files, add the file there so resume can still match work to tasks.

If it fails, that is a failed round (§2). Revert the attempt before giving the task to a fresh subagent.

If it passes:
1. If the task ran in a worktree, bring its changes over:
   - Confirm it started from the commit in its brief (`git -C <worktree> merge-base --is-ancestor <commit> HEAD`); if not, treat the task as a failed round.
   - Stage the task's files as `git -C <worktree> status --short` lists them, since `git diff` leaves out new files (`git -C <worktree> add <files>`), run `git -C <worktree> stash create`, and `git merge --squash` the commit it prints onto the feature branch. If it prints nothing, the subagent committed its work: squash-merge the worktree's `HEAD` instead. Don't commit in the worktree: hooks there fail without dependencies, and they run on your commit in step 2.
   - Remove the worktree with `--force`, which deletes anything left unstaged there, and delete its branch.
   - Re-run the Done-when check, because sibling tasks may already have landed.
2. Stage everything in the diff you checked (`git status` should show nothing else but an uncommitted `minimal-dev/config.yaml`), and commit. One task, one commit.
3. Set the task's Status to `done`.
