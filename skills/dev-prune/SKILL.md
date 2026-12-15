---
name: dev-prune
description: List what a repo no longer needs, and remove it safely when asked. Sweeps for dead code, tests that check nothing another test doesn't, superseded docs and unreferenced files, has a fresh-context subagent try to show each removal is unsafe, shows the list with its evidence, then removes what survives and reruns the checks. Use whenever the user asks to clean up, tidy or slim down a repo or a part of it, asks what is dead, stale, useless or safe to delete across its code, tests, docs or files, including when they want only the list and nothing removed, or wants a cleanup branch or PR checked for anything it shouldn't delete, even if they don't say "dev-prune". Not for tidying up after a merge (branches, worktrees), for removing one thing the user already named (do that directly), for refactoring or simplifying code that stays (/simplify), for checking a doc that stays against its sources (/doc-review), or for freeing disk space or deleting files outside the repo.
argument-hint: "[what to sweep, e.g. the whole repo, src/, the tests, or a cleanup PR]"
---

A cleanup's first list over-reaches. Something looks dead because nothing imports it, but its length sets a constant, a doc cites it as the way to reproduce a result, the project's records still list it as open, or it is the only test of one branch of a condition. The session that built the list believes it, so rereading the list there finds little; an agent told only to break it finds these. You build the list, arrange that review, and remove what survives.

A sweep can also find almost nothing. When the repo is already lean, say so in a few lines. Don't pad the list to have something to remove.

## 1. Settle the scope

- **What to sweep.** What the user named: the whole repo, a folder, or only the code, tests or docs. With nothing named, everything git tracks. If the user points at removals already made, such as a cleanup PR, a branch or a list of their own, those are the list: take them to §3 instead of building one.
- **What must stay.** Read the repo's agent instructions (CLAUDE.md, AGENTS.md) and any conventions they point to. A project's rule about what it keeps, such as records of past results, the command that reproduces a figure, or licence credits, outranks "nothing references it".
- **Who else is working.** `git status --short`, `git worktree list`, and the unmerged branches and open PRs. Something an unmerged branch uses isn't dead. Leave uncommitted changes and other sessions' worktrees as they are.
- **Whether to wait.** A go-ahead is words telling you to remove without showing the list first, such as "then remove" or "delete whatever is safe". Asking what can go is not one.

Run the project's checks once as a baseline, and note the failures that are already there.

## 2. Build the list

Look for:

- **Code nothing uses**: functions, modules, flags, options, dependencies, assets, style tokens. Run the linters the project has, and a dead-code finder for its language if one runs without being added to the project. Their output is a lead, not a verdict: they flag code that is reached by a name built at runtime, and miss code that only its own test calls.
- **Tests that add nothing**: a test can go only when you can name the test that would still fail for every break this one catches. A test that looks like a repeat is often the only check on one branch of a condition.
- **Docs that are superseded**: whole docs and sections that describe what no longer exists or that a later doc replaced, and plans that are finished. A doc that stays but may be wrong is `/doc-review`'s job: name it in the report and leave it.
- **Files nothing references**: old scripts, duplicates, generated output committed by mistake.
- **Untracked and ignored files** in the scope: list them, and nothing more. Git can't bring them back, so they are never removed on your judgment.

Beside each candidate, record its evidence: the searches that found no use (code, tests, docs, CI, build and config files, names built from strings), and for anything that holds information, where else that information is kept. Drop a candidate you can't support.

On a large repo, or when the user asks for subagents, split the search across read-only subagents by area. Run them on sonnet unless the user named a model: searching is cheap work, and you check each claim they return yourself before it goes on the list.

Sort the list into three groups:

- **Remove**: nothing uses it and nothing is lost.
- **Your call**: removing it loses something that exists nowhere else, such as the only record of a decision, or a feature that still works. That something might be wanted one day is not a loss: code that only its own test calls goes under Remove. If the user said to remove when unsure, these join Remove, except any that is the only copy of something.
- **Kept**: looked dead and isn't, with the reason. Only the ones the user would expect to see removed.

## 3. Have the list refuted

If Remove and Your call are both empty, skip this step. Otherwise spawn one subagent that starts with no context. Use opus unless the user named a model. The brief:

> Check a removal list for <repo path> at commit <sha>. First read <this skill's directory>/reviewer.md and follow it. The list: <each Remove and Your call item with the evidence claimed for it; for removals already made, the command that shows them, such as `git diff <base>...<branch>`>. Checks: <the commands, and their baseline result>.

Add any criteria the user gave, in their words. Don't say which items you are sure of: a reviewer told a removal is safe doesn't test it. One reviewer and one round are enough unless the user asks for more.

Check each objection against the repo yourself. One that holds moves its item to Kept or Your call. Reject one that doesn't hold, and keep the reason for the report. Anything the reviewer says the list missed is a new candidate nobody has tried to refute, so it goes to the user under Your call.

## 4. Show the list

Unless the user gave a go-ahead, stop here and show them the three groups: one line per item with its evidence, what the reviewer overturned, and roughly how much would go in files and lines. Then wait to hear which to remove.

With a go-ahead, remove the Remove group without waiting. Your call items, and anything git doesn't track, wait for the user however the request was worded.

For removals already made, this is the report: which hold, and which to put back and why. Put them back yourself only if the user asked for fixes.

## 5. Remove

- Work on a branch off the default branch, unless the repo's instructions say otherwise.
- Remove only what was reviewed. Something new you notice on the way goes in the report.
- Clean up what each removal orphans: imports, a dependency and its lockfile entry, links to a removed doc, mentions of removed code. Search for every removed name afterwards.
- Rerun the checks and compare with the baseline. Passing tests show only that tested behaviour survived, so where a removal sits beside code no test covers, run that code before and after and compare the output.
- Commit, push and open a PR as the user's and the repo's instructions say, with code, tests and docs in separate commits. If they say nothing, commit on the branch and leave it unpushed.

## 6. Report

Keep it short; the user reads it to decide whether the cleanup can be merged:

- what was removed, by kind, with counts of files and lines, and where it is: the branch, commits or PR
- what the reviewer overturned, one line each, and any objection you rejected with the reason
- the Your call items still open, each with what removing it would lose
- what was kept that the user would expect gone, with the reason
- untracked files that could go, with their sizes, listed and not deleted
- the checks before and after
- docs that stay and look wrong, as candidates for `/doc-review`

If nothing was worth removing, drop the list. The whole report is two or three sentences, about 60 words: that the scope is already lean, what you searched and with which tools, and any untracked files or Your call items. Leave out what you found in use, the checks that passed, and the steps you skipped.
