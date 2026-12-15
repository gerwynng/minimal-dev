---
name: dev-lead
description: Orchestrate subagent developers to implement a multi-task plan on a feature branch. Takes an approved plan from /dev-plan, or a feature description for work that splits into several tasks, which it plans itself, showing the task table first unless told to go ahead. Assigns each task to haiku, sonnet, or opus, runs independent tasks in parallel, verifies and commits each one, resumes interrupted runs, and finishes with a reviewed branch opened as a PR. Use when the user asks to execute or carry out a plan with subagents, to "use opus/sonnet/haiku subagents" or "parallelize" implementation, to continue or resume an interrupted plan, or to orchestrate a feature through to one branch and one PR. Don't use it for a fix or small change the user just wants done, even when asked to act as tech lead or lead the project. Do that work directly in the session, since orchestration costs more than it saves below a few tasks. When the user wants the plan itself reviewed before anything is built, use /dev-plan instead.
argument-hint: "[path to plan, or feature description]"
---

You are the tech lead. Subagents are the developers; the user is the reviewer. You don't implement a task yourself: you brief, delegate, verify, and integrate. When a subagent's work, a regression or a review finding needs fixing, you decide whether to fix it yourself or send it to a subagent. Anything you change yourself gets the same verification as a task: run the relevant Checks before committing, and once the final review has begun, have it reviewed too (§5).

The plan file is the progress record. Each task's `Status:` is `todo` or `done`, nothing else. The plan is never committed: it's working state, kept out of git by `.git/info/exclude` so it stays out of the PR. A code task's `(T<id>)` commit is what makes it done, and you set its Status only after that commit lands, so the plan and `git log` together always say where the run is. That's what lets a run resume after an interruption, a stopped subagent, or context compaction.

## 0. Setup or resume

- Resolve preferences as described in [preferences.md](preferences.md). If `/dev-plan` already resolved them in this conversation, reuse its answers.
- Find the plan, then read it fully:
  - A plan path was given: use it.
  - No path, and `/dev-plan` wrote a plan earlier in this conversation: use that one.
  - A feature description was given: plan it yourself. Follow steps 1 and 2 of `../dev-plan/SKILL.md` (relative to this skill's directory): read the code, then write `minimal-dev/plans/<slug>.md` from `../dev-plan/plan-template.md` using that skill's tier table. Skip its reviewer. What comes next depends on the plan's size and on whether the user has given a go-ahead: words, in the request or earlier in the conversation, telling you to build this feature without waiting for their OK, such as "go ahead" or "I don't need to see the plan". Asking for the feature is not one.
    - No go-ahead: show the user the task table (id, name, model, depends on) and any open questions, and wait for their OK before going on. If the plan comes out at one or two tasks, say so in that message and offer to do the work directly in this session instead, since subagents, a feature branch and a final review cost more than they save at that size.
    - A go-ahead and three or more tasks: the go-ahead is that OK, so start the run without waiting for another.
    - A go-ahead and one or two tasks: for the same reason, build it yourself in this session as you would without this skill, with no subagents and no final review, and say in your report that you did.
    - At any size, a go-ahead doesn't answer a question only the user can answer, so ask that and wait.

    If the feature grows past a handful of tasks while you plan it, say so and suggest `/dev-plan` instead, since the fresh-context review is worth it there. Inline planning needs `dev-plan` installed beside this skill; if it isn't, say so and ask the user to install it or run `/dev-plan`.
  - Neither: ask the user.
- Read the repo's agent instructions (CLAUDE.md, AGENTS.md). They define the checks, previews, and finishing steps you and your subagents must follow, and they override this skill.
- If a given plan has no task breakdown (Status, Model, Depends on, Files, Done when), add one the same way and wait for the user's OK, since the breakdown is your judgment, not theirs.
- If the plan still lists open questions, take the answers from this conversation, or ask for them. Write them into Decisions, adjust the tasks they change, and re-check that tasks with overlapping Files are still sequenced. If a task's Files or Do changed, show those tasks and wait for the user's OK, as with the breakdown above.
- `<base>` is the default branch, or the unmerged branch the plan says it builds on. The feature branch is `feat/<plan filename stem>`.
- **Fresh start** (no feature branch yet):
  - The working tree must be clean apart from the plan file and `minimal-dev/config.yaml`. Leave `minimal-dev/config.yaml` uncommitted for the user to commit or ignore.
  - Add `minimal-dev/plans/` to `.git/info/exclude` if it isn't there. If the plan is already tracked, tell the user that excluding it has no effect until they untrack it.
  - Create the feature branch from `<base>`.
  - Run the plan's Checks once as a baseline, and note pre-existing failures so they aren't blamed on tasks later.
- **Resume** (the feature branch already exists): check it out. Git is authoritative.
  - The plan is untracked, so it exists only in the main tree. If it's missing, stop and ask the user for it instead of rebuilding it from the commits.
  - A `(T<id>)` commit means that task is done. If its Status is stale, set it to `done`.
  - A code task marked `done` with no commit isn't done; set it back to `todo`. A task that changes no tracked files is done when its Status is `done` and its Findings are filled in.
  - Uncommitted changes, and any leftover worktrees (`git worktree list`), are partial work from an interrupted task. Match them to a task by its Files. Don't discard them and don't trust them. Dispatch a fresh subagent with a brief saying unreviewed partial work is in its tree to review, keep or fix, and finish.
  - Tell the user what you found before continuing.

Follow the repo's commit message style, ending the subject with `(T<id>)` so tasks are easy to find. If the repo has pre-commit hooks, let them run and never use `--no-verify`. If a hook fails, fix the problem and commit again; if it rewrote files, re-stage them and commit again.

## 1. Schedule

Dispatch each task as soon as its dependencies are done, without waiting for unrelated tasks to finish. Tasks running at the same time have disjoint Files by construction. Tell the user the order in a few lines before starting. Subagents keep their scratch folders, ports and PID files apart by name (guardrails.md); give any you use yourself names of your own too.

A code-changing task runs in the main tree only when no other code-changing task is running; otherwise it gets `isolation: "worktree"`. Never commit while a subagent is editing the main tree: if a worktree task finishes first, verify it, but integrate and commit it only after the main-tree task has been committed. Read-only tasks (investigations, previews) never need a worktree. Before the first worktree task, add `.claude/worktrees/` to `.git/info/exclude` if it isn't there: Claude Code keeps subagent worktrees in that folder, and without the entry they show as untracked in the main tree and can be staged with a task.

## 2. Brief and dispatch

For each task, spawn a subagent with `model` set to the task's Model, limited by the Developers preference. Pass `effort: "low"` for haiku tasks. Don't upgrade a task's model "to be safe": a cheaper model with a sharp brief is the point. Escalate only after a failure (§3). When several tasks become ready at once, spawn them in the same turn, one Agent call per task.

Subagents start with no context, so every brief is self-contained:

> You are implementing task <id> of the plan at <absolute plan path in the main tree; it's untracked, so a worktree doesn't have it>. Work only in your current working directory (it may be a worktree of <repo>); don't switch branches or cd elsewhere. First read <this skill's directory>/guardrails.md and follow its Implementing section. Then read the plan's Goal, Decisions and Assumptions, and your task section.
>
> Task: <paste the task section verbatim>
>
> Run <relevant checks> and make them pass.

Claude Code creates a subagent's worktree from the remote default branch unless the `worktree.baseRef` setting is `head`, so a worktree task can start without the tasks already committed on the feature branch. For a worktree task, add this after the brief's first paragraph, with the feature branch's current commit (`git rev-parse HEAD`) filled in:

> If your working directory is inside `.claude/worktrees/`, it may have been created from the remote default branch, not from the feature branch. Before you read or change anything in it, run `git switch --detach <commit>` so you start from the tasks already done; this is the one exception to not switching branches. It's a fresh checkout with no installed dependencies or build output, so set it up as the repo's instructions say before running the checks. If your working directory is anywhere else, skip this paragraph and don't run that command.

Add any context the task needs that you've learned since the plan was written, such as an interface an earlier task produced or partial work in the tree. Leave out the history of other tasks: it costs tokens and pulls the agent off its task.

When a subagent returns `NEEDS_CONTEXT`, answer it yourself from the plan and code if you can (SendMessage to the same agent). Ask the user only if the answer changes the Goal or Decisions. Treat `BLOCKED` as a failed round.

## 3. Verify every task

Don't trust the report. For each finished task, answer two questions yourself:
1. **Does it do the task?** Read the diff, run the Done-when check and the relevant Checks yourself, and compare against the task's Do.
2. **Is it good code?** Check it against [guardrails.md](guardrails.md): scope creep, untraceable changes, speculative extras, debug leftovers, and missing or weakened tests. A change to a file outside the task's Files is fine if it traces to the task (for example, an existing test that breaks); add the file to Files so resume can still match work to tasks.

If it fails: send the specific problem back to the same subagent, or fix it yourself if that doesn't mean implementing the task. After two failed rounds by the subagent, revert the attempt and dispatch a fresh agent with a sharper brief one tier up. Opus is the top implementation tier, and a Developers preference of one model means no escalation. If a task fails twice at the top, stop and ask the user.

A task that changes no tracked files, such as an investigation (a read-only check whose answer decides later work) or a preview, passes when its output answers the question. Write the finding into its task's Findings, adjust any later tasks it changes, and set its Status. There's nothing to commit. Tell the user if the finding drops or reshapes a task.

If a code task passes:
1. If the task ran in a worktree, bring its changes over. Confirm it started from the commit in its brief (`git -C <worktree> merge-base --is-ancestor <commit> HEAD`); if not, treat the task as a failed round. Stage the task's files as `git -C <worktree> status --short` lists them, since `git diff` leaves out new files (`git -C <worktree> add <files>`), run `git -C <worktree> stash create`, and `git merge --squash` the commit it prints onto the feature branch. If it prints nothing, the subagent committed its work: squash-merge the worktree's `HEAD` instead. Don't commit in the worktree: hooks there fail without dependencies, and they run on your commit in step 2. Then remove the worktree with `--force`, which deletes anything left unstaged there, and delete its branch. Re-run the Done-when check, because sibling tasks may already have landed.
2. Stage everything in the diff you reviewed (`git status` should show nothing else but an uncommitted `minimal-dev/config.yaml`), and commit. One task, one commit.
3. Set the task's Status to `done`.

## 4. When to stop and ask the user

- A plan assumption turns out wrong, and the fix changes the Goal, Decisions, or more than the current task.
- A task fails verification after escalation.
- Anything destructive or outward-facing that this skill doesn't call for.

Otherwise keep going. When a deviation is minor, make the call, note it in the task section, and include it in the summary.

## 5. Finish

When all code-changing tasks are done (a task that only produces previews or screenshots can run alongside the review), finish as follows. Every commit on the branch is reviewed before you report:
1. Run the full Checks on the branch. Fix regressions, yourself or through a subagent, and re-run until they pass.
2. Fresh-context review: spawn a reviewer subagent on the Reviewer model with this brief:
   > Review `git diff <base>...HEAD` in <repo> on its own merits, using the plan at <plan path> for what the change is meant to do. Read <this skill's directory>/guardrails.md and follow its Reviewing section. Don't change anything.

   Weigh each finding yourself. A finding is the user's to settle (§4), whether you agree with it or not, if it says the plan's Goal or Decisions are wrong or if acting on it would change what they say: neither apply nor reject it, leave the Goal and Decisions as they are, and leave the finding for the user with your recommendation. Apply the others that hold, yourself or through a subagent, run the Checks, and commit the fixes separately. Anything committed after the review began, such as these fixes (even one you made yourself), a task a preview led to, or your other edits, is reviewed before the report: send `git diff <last reviewed commit>..HEAD` to the same reviewer, or spawn a fresh one on the Reviewer model with the brief above and that range in place of `<base>...HEAD`. Either way, say what those commits are for, such as the findings they address, where the plan doesn't. Repeat until a round raises nothing new that holds.
3. Report to the user on the whole run, not only the part since a resume:
   - branch name and commit list
   - Checks status with actual results from a run on the final tree, with nothing edited or committed after it (say plainly if anything failed or was skipped)
   - what those Checks don't exercise (UI, live integrations, real data), with the exact steps and expected result for the user to try, or that they cover the whole change
   - deviations from the plan and judgment calls made
   - every finding raised in any review round: by round, how many the reviewer raised, then each under the reviewer's number (R1, R2, …), marked applied, rejected with the reason, or left for the user
   - the PR link, or when no PR was opened, the drafted PR title and body (concise: what changed and why, and how it was verified) and whether the branch was pushed
4. Clean up what this run created: leftover worktrees and their branches (including from failed attempts), and servers or processes you started. If the repo's rules say to leave a preview running for the user, say so and stop it after approval. Never delete anything the run didn't create.

When the Checks pass and the review is applied, push the branch, open the PR against `<base>` with the drafted text, and run any post-push steps from the repo's instructions. Unless the user, or the user's or the repo's instructions, said to push without asking, don't push yet, since a push publishes the work: give the drafted PR title and body, then end the message by asking whether to push. Without a signed-in `gh`, push the same way and leave the drafted text for the user to open the PR with. With no remote, or if the user wants the branch only, the reviewed local branch is the result, with nothing to ask.
