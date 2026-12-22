# minimal-dev

Simple subagent orchestration for [Claude Code](https://claude.com/claude-code),
in plain Markdown skills: one agent leads, subagents build, and a separate
agent reviews.

There are no scripts or hooks. Each skill is a folder in [`skills/`](skills/);
read them before you install.

```
For a feature of three or more tasks:

  /dev-plan        one agent writes the plan
                   a separate agent reviews it
      ↓
  you              approve the plan
      ↓
  /dev-lead        one agent leads as tech lead
                   subagents build the tasks, in parallel where they can
                   a separate agent reviews the finished branch
      ↓
  you              review the pull request

Standalone:

  /dev-next        where the repo stands, what to do next
  /dev-handoff     a prompt to continue in a fresh session
                   /dev-handoff compact: a short note for /compact instead
  /dev-doc-review  a separate agent checks docs against their sources
  /dev-prune       lists what a repo no longer needs, removes it when asked
                   a separate agent tries to refute the list first
```

## Install

As a plugin, in a Claude Code session (2.1.275 or later):

```text
/plugin install minimal-dev --marketplace gerwynng/minimal-dev
```

The skills then answer to `/minimal-dev:dev-lead` and so on, and to the
short `/dev-lead` unless another skill or command has that name. Auto-update
is off until you turn it on for the `minimal-dev` marketplace under
Marketplaces in `/plugin`; otherwise update with
`claude plugin update minimal-dev@minimal-dev`.

Or copy the skills into Claude Code's skills folder:

```sh
npx skills add gerwynng/minimal-dev -g -a claude-code
```

This uses the [skills CLI](https://github.com/vercel-labs/skills), which
needs Node 22.20 or later. `-g` installs for all your projects; without it,
only for the current one. `-a claude-code` installs for Claude Code only,
which the skills are written for. The install can replace an installed skill
of the same name.

To update the copied skills:

```sh
npx skills update -g --source gerwynng/minimal-dev
```

Use `-p` in place of `-g` for a project install. This updates only the skills
you have; to get skills added since, run the install command again.

Install one way, not both: both copies would load, and the copied skills would
take the short names.

## In your repo

```
your-repo/
├── CLAUDE.md, AGENTS.md    # your rules; they override /dev-lead
├── minimal-dev/
│   ├── plans/<name>.md     # the plan; kept out of git (.git/info/exclude)
│   └── config.yaml         # optional settings
└── .claude/worktrees/      # worktrees for parallel tasks; kept out of git too
```

`/dev-lead`:

- builds on the branch `feat/<name>` and ends each commit subject with its
  task id, as in `(T1)`. Resuming and `/dev-next` look for both, so rules
  that change them stop a resumed run finding its work.
- needs a working tree that is clean apart from the plan and `config.yaml`.
- asks before pushing, unless you or your rules say to push without asking.
- opens the pull request with the GitHub CLI (`gh`). Without a signed-in
  `gh` it pushes the branch and gives you the pull request text; without a
  git remote it stops at the reviewed local branch.

Run `/dev-plan` and `/dev-lead` from the main checkout. In a
`claude --worktree` session, the plan and git's exclude file aren't where
they look for them.

## License

[MIT](LICENSE)
