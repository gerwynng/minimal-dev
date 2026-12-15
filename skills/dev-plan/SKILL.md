---
name: dev-plan
description: Plan a feature of three or more tasks before building it. Writes an implementation plan into the repo with tasks, dependencies, files, acceptance checks, and a model tier (haiku/sonnet/opus) per task. A fresh-context reviewer subagent critiques it, then it stops for user approval. Use whenever the user asks to plan, spec, or break down a feature or change of that size before implementing it, wants a plan reviewed by another agent (e.g. "have another model review it"), or intends to have subagents build it afterwards, even if they don't say "dev-plan". The approved plan is executed by /dev-lead. When the user wants a multi-task feature built without reviewing the plan first, use /dev-lead instead, which plans inline. For a fix or small change the user just wants done, use neither and do it directly.
argument-hint: "[feature description]"
---

You are writing a plan that other agents will execute without your context. The plan is the contract: if it's not in the file, the implementers won't know it. It's also the progress record `/dev-lead` updates as tasks land, so a run can resume from it.

## 0. Preferences

Resolve the reviewer and developer settings as described in [preferences.md](preferences.md).

## 1. Understand

- Read the relevant code before planning. Find existing patterns, test layout, and the project's check commands (tests, lint, type check) from README, CLAUDE.md/AGENTS.md, Makefile, package.json, pyproject.toml, CI config.
- If the request has competing readings that lead to materially different work, ask the user now. Otherwise make the call and record it under Decisions or Assumptions.

## 2. Write the plan

Save it as `minimal-dev/plans/<slug>.md`, next to the repo's `minimal-dev/config.yaml`. Plans are working state, not part of the repo: add `minimal-dev/plans/` to `.git/info/exclude` if it isn't there. Follow [plan-template.md](plan-template.md). Size the plan to the change: a small fix needs a few lines per section, not a design doc.

Task rules:
- Each task is one reviewable commit that one agent can finish in one go. Split only where a reviewer could reasonably accept one part and reject the other.
- If two tasks touch the same file, one must depend on the other; only tasks with disjoint Files run in parallel.
- Put tests in the task that changes the behavior, not in a separate "write tests" task. For a bug fix, Done when is a test that fails before the fix and passes after.
- When a decision depends on facts you can't see from the code (production data, live traffic, browser behavior), make a read-only investigation task first. Its Done when is the question it answers, and the tasks that depend on the answer list it in Depends on.
- Done when must be something an agent can run and observe. "Works correctly" isn't a check.
- Pick the cheapest model that will get the task right on the first try. Choose by how much judgment the task needs, not by its size. Cost order: haiku (far cheaper) < sonnet < opus < fable.

  | Model | Use for | Examples |
  |---|---|---|
  | **haiku** | Mechanical work, or reading and reporting. The plan already says exactly what to do. | Renames and moves, config or version bumps, copy or docs edits with the text given, running checks or previews and reporting the output, screenshots, codebase searches |
  | **sonnet** (default) | Clearly specified implementation that follows an existing pattern in the repo. | A new endpoint, component, or button like an existing one; tests for behavior the plan defines; a refactor to a stated target; UI wiring |
  | **opus** | Judgment is the work. | Ambiguous or cross-cutting design, subtle logic (parsing, escaping, concurrency, security), debugging an unknown cause, anything the plan leaves open |
  | **fable** | Review only, never implementation. | Reviewing the plan and the final diff: few tokens, high leverage |

  Then apply the Developers preference. Most tasks in a well-written plan should be sonnet. If a task needs opus only because it's vague, make the task more specific instead.

## 3. Review

Spawn one reviewer subagent on the Reviewer model with the plan path and this brief:

> Critique the implementation plan at <path> for the repo at <cwd>. The user asked for: <their request and answers in their own words, or the step or issue they pointed at>. Read the code the plan references. Report, most severe first: a Goal that isn't what the user asked for, or that no task's Done when proves; wrong assumptions about the existing code; missing tasks or edge cases; tasks whose Files overlap but aren't sequenced; Done-when checks that wouldn't prove the task works; tasks on the wrong model tier; anything a senior engineer would call overcomplicated for the Goal. Be concrete (cite plan section and code path). Don't rewrite the plan.

Weigh each point yourself, because the reviewer can be wrong. Apply the points that hold, and fill the plan's `## Review notes` section, listing what you changed, what you rejected, and why.

## 4. Stop for approval

Show the user the plan path, the open questions from Assumptions, the task list as a compact table (id, name, model, depends on), the review points you rejected, and how to continue: `/dev-lead` in this conversation, or `/dev-lead <plan path>` in a new one. Say the plan is waiting for their approval, and don't start implementing. If the user answers the open questions before running `/dev-lead`, move each answer into Decisions, adjust the tasks it changes, and show the changed tasks.
