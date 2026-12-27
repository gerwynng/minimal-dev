# Preferences

`/dev-plan` and `/dev-lead` share two settings.

| Setting | Options | Default |
|---|---|---|
| Reviewer | opus, fable | opus |
| Developers | auto, or one of haiku, sonnet, opus | auto |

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
repo's file by default, or the `~/.config` one for all projects, creating or
replacing it. Never write to CLAUDE.md, AGENTS.md, or anything under `.claude/`,
which belong to the user.

**Reviewer** reviews the plan that `/dev-plan` writes. If fable can't be used
(the harness or the account rejects it, or a usage or rate limit stops it), run
the review on opus and tell the user once.

**Developers** limits which models `/dev-lead` builds with. With `auto`, each
task uses the Model the plan gives it. With one model, every task uses it and
escalation stops there. Any other value means `auto`; tell the user once.
