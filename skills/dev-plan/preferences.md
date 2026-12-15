# Preferences

Both skills share two settings. This file is identical in `dev-plan` and
`dev-lead` so each skill works on its own; change both copies together.

| Setting | Options | Default |
|---|---|---|
| Reviewer | opus, fable | opus |
| Developers | auto, or one of haiku, sonnet, opus | auto (the tier table) |

**Where they come from**, first match wins:

1. What the user said in this conversation.
2. The repo's `minimal-dev/config.yaml`.
3. `~/.config/minimal-dev/config.yaml`.

Otherwise use the defaults without asking, and mention once, in your final
message, that preferences can be set in those files:

```yaml
reviewer: opus
developers: auto
```

Write a config file only when the user asks to remember their choices: the
repo's `minimal-dev/config.yaml` for this repo (the default when they don't
say), or `~/.config/minimal-dev/config.yaml` for all projects, creating or
replacing the file. Never write to CLAUDE.md, AGENTS.md, or anything under
`.claude/`. They belong to the user and may be shared, generated, or just an
include of another file, and Claude Code guards `.claude/` against writes.

**Reviewer** set to fable falls back to opus whenever fable can't be used for the review:
the harness or the account rejects the model, or a usage or rate limit stops
it. Run the review on opus instead, and tell the user once that opus reviewed.

**Developers** limits which models implement tasks. With `auto`, each task uses
the tier the plan assigns. With one model, every task uses it and escalation
stops there. Any other value means `auto`; tell the user once.
