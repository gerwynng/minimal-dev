# Resuming a run

- The plan is untracked, so it exists only in the main tree. If it's missing, stop and ask the user for it instead of rebuilding it from the commits.
- A code task is done if it has a `(T<id>)` commit, and `todo` if it doesn't: correct any Status that disagrees. A task that changes no tracked files is done when its Status is `done` and its Findings are filled in.
- Run the Checks before building on those commits, since nobody may have checked the last ones. Have what fails fixed first.
- Uncommitted changes, and any leftover worktrees (`git worktree list`), are partial work from an interrupted task. Match them to a task by its Files. Don't discard them and don't trust them. Dispatch a fresh subagent with a brief saying unreviewed partial work is in its tree to review, keep or fix, and finish.
- If the work is in a worktree, have it finished there, then verify it and bring it over as [parallel.md](parallel.md) says. You don't have the commit from its first brief, so check instead that the worktree's `HEAD` contains the commits of the tasks it depends on.
- Tell the user what you found before continuing.
