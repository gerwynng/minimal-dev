---
name: dev-handoff
description: Write a handoff so the current work can carry on after a break. By default it is one self-contained prompt for a fresh session, whatever the reason, such as context running out, a /clear, a new session, another repo, or pausing the project until later. When the user says they are compacting this session, it is a short /compact note instead. Checks git and PR state first, except for the note, then prints the handoff in one fenced block, or just the command when the next step is one. Use when the user asks for a handoff, a handoff prompt, a prompt or one-liner for a new or fresh session, what to paste after /clear, or how to pick the work up again after compacting, clearing, or stopping for the day, even if they don't say "dev-handoff". Not for a summary the user wants to read in this session, a PR description, or notes for a human teammate.
argument-hint: "[compact, or a focus, e.g. the contact page]"
---

The reader is a fresh session with none of this conversation: what isn't in the prompt, it won't know. Keep the prompt short without being asked: every line the reader doesn't need hides one it does. The one exception is a session about to be compacted (§2).

The argument `compact` on its own asks for the compact note (§2). Any other argument is a focus: hand off only that work. With no argument, hand off the open work of this session.

## 1. Check state

For a compact note, skip these checks: this session can still run them after compacting.

Memory of a long session drifts from what git says, and where they disagree, git wins. Run these in each repo the work touched, each as its own command, not joined with `&&` or `;`, which a worktree guard refuses:

- `git branch --show-current`, `git status --short`, and `git log --oneline -5`. An empty branch name means a detached HEAD: report the commit SHA instead.
- `git log --oneline @{u}..` for unpushed commits (no upstream means nothing is pushed)
- `gh pr view --json url,state,isDraft` if `gh` is available and the branch has a remote
- `git worktree list` if the work is in a worktree

Then open the documents the work follows, such as a plan, spec, design doc, or the README section it implements, so that the prompt points to files you have seen this session and not to ones a summary mentions.

If a check fails, get it to run before writing anything: look for a project note about the tool, such as one in CLAUDE.md, and follow it. If it can't be run at all, say in State which one, and that what it would have confirmed is not verified: a caveat given only to the user never reaches the next session.

A test, build, or deploy counts as passing only if it ran this session after the last edit to what it covers; otherwise write "not verified", since a stale "tests pass" is the claim most likely to send the next session the wrong way. Don't commit, push, or finish the work yourself: the handoff describes the state, it doesn't change it.

## 2. Compact note, one-liner or full prompt

**Compact note.** When the user says they are about to compact this session, the reader keeps a summary, and a full prompt would mostly repeat it. The handoff is then one line for the user to run, `/compact Keep: <note>`, with a note of at most 60 words:

- **Now**: the step under way.
- **Waiting for**: answers the user owes, including to offers you made, and processes still running that this session started or the user told you about, each with its host and ID. Check that a process is alive; if you can't, write "last seen".
- **Next**: the next steps, each with any limit the user set on it, such as a spending cap.

Leave out any of these with nothing in it, and everything else: the summary covers it. Outside the block, say only that there is nothing to paste after compacting, and that if they `/clear` or start a new session instead, they should ask for the full prompt.

If the user says only that context is running out, or it's unclear whether they will compact or start fresh, don't ask: use one of the forms below, which work either way.

**One-liner.** If the next step is a single command that needs no other context to run correctly (for example `/dev-lead <plan path>`), the handoff is that line alone, with absolute paths. Before choosing it, check that whatever the command reads, such as the plan file, already holds what this session decided; if it doesn't, the tree has uncommitted work the command doesn't know about, or a question for the user is still open, write the full prompt (§3).

## 3. Write the full prompt

These sections, in this order. Leave out a section that has nothing in it. Don't copy out what a Read first file records, provided you opened that file this session and the next session can reach it: a decision in it keeps one clause and its owner in Decisions and leaves the reasoning to the file, and a gotcha in it needs no line. Where the session departed from the file, say so, because the next session will otherwise follow the file.

1. **Goal**: what the work is for, in one or two sentences.
2. **State**: for each repo, its path, branch, PR link, and what is committed, pushed, and deployed, and what isn't. Name uncommitted files explicitly. Say which checks ran, against which commit, and with what result.
3. **Decisions**: what is already decided, and the options rejected with the reason, so the next session doesn't reopen them. Mark which were the user's calls and which were your own, such as how to build something: the next session may revisit yours, but not theirs.
4. **Open questions**: what the next steps rest on that only the user can settle and hasn't, such as a requirement you inferred, a proposal they didn't answer, a request you could read two ways, or work you planned to add that they didn't ask for, however sensible: the next session would otherwise build it as if they had. Write each as a question for the user, with your guess marked as a guess. Something a test or a look at the code would settle isn't one.
5. **Next steps**: numbered, concrete. A step that rests on an open question says so.
6. **Verify**: the exact commands, and what passing looks like.
7. **Gotchas**: things that cost time this session and would again, each with what triggers it and what gets past it. A problem that is over for good, such as a full disk since cleared or a network drop, isn't one. Report what it left behind where that belongs, for example a check that never ran under State, and name the problem there in a few words, without the error text, so the next session knows the failure wasn't the code's.
8. **Read first**: the files to open before starting, with a few words on what each one settles. In a repo there is always something to list: the documents you opened in §1, or the files the next step changes when there are none. If the work is on a branch other than the default, name that branch here too, as in `Read first (on feat/x)`: the next session may start on the default branch, where a file committed only on the work's branch isn't.

Rules:
- Absolute paths, exact names and exact commands. No "as discussed", "the earlier fix", or anything else that needs this conversation.
- One line per fact, with at most a clause of why. A handoff for one task in one repo fits in about 250 words, and few need more than 500. If the draft runs longer, cut before printing.
- Cut what the next session gets anyway: the rules CLAUDE.md or AGENTS.md will load for it in the repo where it starts, what `git log` and `git diff` show, and the story of how the session got here, including anything you got wrong and have since corrected.
- Short, not lossy. Keep every decision, gotcha, open question, and unverified claim the next session can't recover. Don't trim a sentence until it could be read two ways.
- Nothing goes in as settled unless the user said it or you checked it this session.
- State facts the next session can check, not instructions to re-investigate them.

## 4. Output

Print the handoff in one fenced code block, so it copies in one go. Start a full prompt with an as-of line giving the date and each repo's HEAD commit, so a session that gets it days later can check only what changed since. If the prompt itself contains a fenced block, fence the outer block with four backticks. Outside the block, apart from what §2 asks for with a compact note, add only what the user must do before the break, such as committing work that exists nowhere else or answering an open question, in a sentence or two. Don't write a file unless the user asks for one.
