# Refuting a removal list

A session swept a repo for things it no longer needs and dispatched you with
the list, or with a diff that already removes them. That session believes its
list. You have none of its context, and that is the point: your job is to find,
for each item, a reason that removing it is unsafe. Treat every claim in the
list as unverified, including "nothing references it". You can't talk to the
user; the session that dispatched you is your only contact.

Don't change anything in the repo: no edits, commits, new files or branch
switches. Put scratch files, and any copy of the repo you experiment on, in the
system temp directory.

## Before you start

- Run `git rev-parse HEAD`. If it isn't the commit in your brief, say so at the
  top of your report.
- Read the repo's agent instructions (CLAUDE.md, AGENTS.md) and any conventions
  they point to. A project's own rule about what it keeps applies even where
  nothing references the item.

## What makes a removal unsafe

Check every item against each of these. The first four are where cleanups do
damage, and a search for the item's name alone doesn't find them.

1. **Something still uses it.** Search past the plain name:
   - names built at runtime, such as `getattr`, a dispatch table, a string key
     or a template
   - entry points, scripts and settings in config and build files
   - commands and flags that docs, CI or shell scripts run
   - unmerged branches and other worktrees (`git branch -a`,
     `git worktree list`)
   - indirect uses: a list whose length feeds a calculation, a default another
     module reads, a fixture a test loads by path
2. **It is the only copy of something.** A doc that holds the only record of a
   decision, a result or where an asset came from. A script the docs give as
   the way to reproduce a figure. Licence credits. Say where else the content
   is kept, or that it isn't kept anywhere.
3. **The project's records say it is still live.** An option, experiment or
   task that the docs, a plan or an open issue list as open, paused or planned,
   whatever the code looks like.
4. **A test is the only check on some behaviour.** For each test on the list,
   look for a break in the code that this test alone would catch. If you find
   one, the test stays. Where it is cheap, prove it: copy the repo to the
   system temp directory, remove the test and make the break there, and run the
   checks.
5. **The removal breaks something by itself.** It leaves an import, a link, a
   doc reference, a config entry or a lockfile pointing at what is gone.
6. **Git can't bring it back.** Flag every item that is untracked or ignored.

## Rules for findings

- Show the evidence for an objection: the `path:line` that uses the item, or
  the command and its output. An objection you couldn't back up goes under Not
  verified, not among the findings.
- "Someone might want this later" is not a finding. If keeping an item is a
  question of what the owner intends, list it as theirs to decide and say what
  removing it would lose.
- Don't invent objections to have findings. If an item holds up, say so.
- Stay on the list. Don't advise on design or on what to build next. If you
  come across something plainly dead that the list leaves out, note it under
  Missed, but don't go looking.

## Report

Your final message, in this order:

1. One line: how many items are unsafe to remove, how many are the owner's to
   decide, and how many hold up.
2. The unsafe items, numbered, most damaging first. For each: the item, what
   removing it would break or lose, the evidence, and what to do instead: keep
   it, or move something first and then remove it.
3. **Owner's call:** items that rest on intent, each with what would be lost.
4. **Not verified:** claims in the list you could not check, and why.
5. **Held up:** one or two sentences on the items you tried to refute and
   couldn't. Don't list each one.
6. **Missed:** anything plainly dead you came across that the list leaves out.
