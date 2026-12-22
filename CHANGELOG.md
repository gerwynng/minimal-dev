# Changelog

Notable changes to the skills, newest first. Versions follow
[Semantic Versioning](https://semver.org/):

- **Major:** renames or removes a skill, setting or file path, so existing
  setups break.
- **Minor:** adds a skill or setting, or new behaviour to a skill.
- **Patch:** fixes that need no action from users.

Until 1.0.0, a breaking change bumps the minor version, not the major.

## Unreleased

## 0.2.0 - 2026-12-22

- `/dev-handoff compact` prints a one-line `/compact` note, not a full prompt,
  for when you are about to compact the session.
- `/dev-handoff` leaves mistakes the session has already corrected out of the
  full prompt.

## 0.1.0 - 2026-12-19

- First public release, with six skills: `/dev-next`, `/dev-plan`,
  `/dev-lead`, `/dev-handoff`, `/dev-doc-review` and `/dev-prune`.
- Installs as a Claude Code plugin from its own marketplace:
  `/plugin install minimal-dev --marketplace gerwynng/minimal-dev`.
