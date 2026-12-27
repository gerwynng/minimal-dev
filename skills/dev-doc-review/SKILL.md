---
name: dev-doc-review
description: Have a fresh-context subagent review documentation before anyone relies on it, checking each number and claim against its source, then apply the findings that hold. Use whenever the user asks for an independent, fresh or second review of docs, doc edits, a README, a write-up or recorded results, such as "get a second opinion on the doc edits", "have a subagent check the documentation is concise, clear and not misleading", or "have another model check the docs for anything stale or superseded", even if they don't say "dev-doc-review". Covers the doc edits of this session, a PR or branch, or whole files. Not for reviewing code (/code-review) or a plan before it is built (/dev-plan), for a self-review the user asked for, or for writing new docs.
argument-hint: "[what to review, e.g. this session's doc edits, a PR, or docs/plan.md]"
---

The session that wrote a doc already believes its claims. What misleads a later reader is mostly invisible in the prose: a number that doesn't match its source, a conclusion broader than what was tested, an older line the edit now contradicts. You arrange a review by an agent without the session's context, then decide what to do with what it finds.

## 1. Settle the scope

State what is under review as commands the reviewer can run:

- **This session's doc edits** (the default): the commits this session made (`git show <sha>` for each), a range (`git diff <base>...HEAD -- <paths>`), or uncommitted changes (`git diff -- <paths>`). Leave out commits other sessions made, even to the same files: another session may still be working on them.
- **A PR or branch** the user named: its diff against the base, with that branch checked out.
- **Whole files** the user named, or asked to have checked for stale or superseded text: the files as they stand, since a diff can't show text that went stale after it was written.

If you can't tell which edits the user means and the readings would put different text under review, ask. Note `git rev-parse HEAD` for the brief, so you and the reviewer read the same tree. Don't commit anything to prepare for the review.

## 2. Brief the reviewer

Spawn one subagent that starts with no context. Use opus unless the user named a model. The brief:

> Review documentation in <repo path> at commit <sha>. Scope: <the scope from §1, as commands>. First read <this skill's directory>/reviewer.md and follow it. Sources: <where the facts in the docs come from, as paths and commands: result files, code, logs, the command that reproduces a number>.

If the user gave criteria of their own, add them in the user's words.

Don't list problems you suspect, summarise what the edits say, or say which claims you are sure of. A reviewer told what to look for confirms it, and one told a claim is solid doesn't check it.

One reviewer is enough unless the user asks for more.

## 3. Weigh the findings

- Check each finding against the source yourself before changing anything: the reviewer can be wrong.
- Apply the findings that hold. Take any number in the fix from the source, not from the reviewer's suggested text.
- Prefer the fix that removes text: a doc that grows with every review stops being read. Cut a claim back to what was checked instead of adding a caveat after it, give only the current result where a later run of the same measurement replaced one, and link to where a fact is recorded instead of restating it.
- Keep fixes to the scope, plus older text anywhere in the docs that the edits contradict or that repeats a fact you correct; grep for both. Anything else the reviewer noticed outside the scope, and any such text another session is still working on, goes in the report unchanged.
- A finding only the user can settle, such as a decision the doc attributes to them that they didn't make in this session, goes to the user as a question. Don't settle it in the doc with your guess.
- Reject a finding that doesn't hold, and keep the reason for the report.

**If a fix rewrote a conclusion or an explanation,** have the same reviewer (SendMessage) check the diff of your fixes against the sources, and apply what holds. Its answer comes later: until then, tell the user in one line that the check is running, and save the report (§4) for after it, so that they get one report and not two. Do this once. If it can't be done, or those last fixes changed a conclusion again, say in the report that nobody has reviewed the new text.

Commit the fixes as your instructions (CLAUDE.md, AGENTS.md) say. If they say nothing about it, leave the fixes uncommitted and say so.

## 4. Report

The user reads this to decide whether they can trust the docs and whether they can stop here. Keep it to about 150 words, in this order, and leave out a line that has nothing to say:

- **What is left for the user:** a question only they can answer, a claim they would act on that nobody could verify, a fix that isn't committed or pushed, a PR waiting for them, or work from this session that is unfinished or still running. If there is nothing, say that they can stop here.
- **Corrections:** anything you told the user earlier in this session that a finding shows was wrong, since they may have acted on it. Never cut these to fit.
- **Fixed:** what was reviewed, by which model, and the commit with the fixes, or that they are uncommitted. Then what would have misled a reader, the five most serious in a few words each, and a count of the rest and of wording fixes.
- **Not settled:** findings you rejected, each with the reason, what the reviewer could not verify, any superseded result you dropped and where it can still be found, and anything outside the scope that you left as it is.

If the review found nothing significant, the whole report is about 60 words: what is left for the user or that they can stop here, that nothing significant was found, what was reviewed and by which model, the sources it was checked against, one sentence on what could not be verified, and a count of any wording fixes with where they are. Don't list the checks that passed.
