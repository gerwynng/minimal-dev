# minimal-dev

Simple orchestration for [Claude Code](https://claude.com/claude-code), in a
few small skills: one agent leads, subagents build, and a separate agent
reviews.

The skills are plain Markdown, with no scripts or hooks. Each is a folder in
[`skills/`](skills/); read them before you install.

```
For a feature of three or more tasks:

  /dev-plan    one agent writes the plan
               a separate agent reviews it
      ↓
  you          approve the plan
      ↓
  /dev-lead    one agent leads as tech lead
               subagents build the tasks, in parallel where they can
               a separate agent reviews the finished branch
      ↓
  you          review the pull request

Standalone:

  /dev-next    where the repo stands, what to do next
  /handoff     a prompt to continue in a fresh session
  /doc-review  a separate agent checks docs against their sources
```

## Install

```sh
npx skills add gerwynng/minimal-dev -g -a claude-code
```

This uses the [skills CLI](https://github.com/vercel-labs/skills). `-g`
installs for all your projects; without it, only for the current one.
`-a claude-code` installs for Claude Code only, which the skills are written
for.

## License

[MIT](LICENSE)
