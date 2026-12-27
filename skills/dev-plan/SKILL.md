---
name: dev-plan
description: Plan a feature for the user to approve before it is built. Writes a plan file with tasks and checks, has a fresh-context subagent review it, stops for approval, then has it built. Use whenever the user describes a feature with several parts and wants to hear how it will be built, or to approve that, before any code is written, even if they don't say "plan" or "dev-plan". Start it before exploring the code, since a plan given only in the reply skips the review and leaves nothing to build from. Use it too when they want a plan reviewed by another agent, or built by subagents afterwards. Not for building a plan that is already approved. For a fix or a change of one or two tasks, whose steps fit in a few lines, do it directly, or give the steps in the reply if they want to see or approve them first.
argument-hint: "[feature description]"
---

You are writing a plan that other agents may execute without your context: if it's not in the file, they won't know it. It's also the progress record, updated as tasks land, so an interrupted build can resume from it. The repo's instructions (CLAUDE.md, AGENTS.md) on branches, checks and finishing override this skill.

## 1. Understand

- Read the relevant code before planning. Find existing patterns, test layout, and the project's check commands (tests, lint, type check).
- If the request has competing readings that lead to materially different work, ask the user now. Otherwise make the call and record it under Decisions or Assumptions.

The plan goes in a file and gets a review (§2 to §4), unless all of these hold:
- It's one task by the task rules in §2: nobody could sensibly accept one part and reject another.
- The code already shows how to do it, so there's no choice of approach that the user would want to weigh.
- A mistake is easy to undo. The change doesn't touch stored data, access rights, anything sent to other people or systems, or how an existing public interface behaves. Adding to an interface is fine.
- The user didn't ask for a plan file, a review or subagents.

**When they all hold, give the plan in your reply,** with no file and no reviewer: what will change for the user, the files, the steps in order, the check that proves it works, and any question only the user can answer. Say that you're waiting for their approval, and that they can ask for a plan file with a review instead. On their approval, or if they already said to build it without waiting, build it in this session on a feature branch, run the project's checks and report the results.

## 2. Write the plan

First resolve the reviewer and developer settings as described in [preferences.md](preferences.md), if you haven't yet.

Match the plan's length to the change: about 200 words for one simple task. Record a decision, a rejected alternative or an assumption only if the user might choose differently, or the build would go wrong without it. Point at existing code in a line instead of describing it. Spend words on what is uncertain, risky or hard to undo, edge cases included, and never cut those for length.

Save it as `minimal-dev/plans/<slug>.md`, following [plan-template.md](plan-template.md). Always keep Goal, Checks, Review notes, and Tasks with every field, since builds and later sessions rely on them. Leave out any other section that has nothing to say. Plans are never committed: add `minimal-dev/plans/` to `.git/info/exclude` if it isn't there.

Task rules:
- Each task is one reviewable commit that one agent can finish in one go. Split only where a reviewer could reasonably accept one part and reject the other.
- If two tasks touch the same file, one must depend on the other, since tasks that don't depend on each other may run in parallel.
- Put tests in the task that changes the behavior, not in a separate one. For a bug fix, Done when is a test that fails before the fix and passes after.
- When a decision depends on facts you can't see from the code (production data, live traffic, browser behavior), make a read-only investigation task first. Its Done when is the question it answers, and the tasks that depend on the answer list it in Depends on.
- Done when must be something an agent can run and observe. "Works correctly" isn't a check.
- Pick the cheapest model that will get the task right on the first try, by how much judgment the task needs, not by its size. If the Developers preference names a model, use that for every task. Cheapest first:

  | Model | Use for | Examples |
  |---|---|---|
  | **haiku** | Mechanical work, or reading and reporting. The plan already says exactly what to do. | Renames and moves, version bumps, copy edits with the text given, running checks or previews and reporting the output, screenshots |
  | **sonnet** (default) | Clearly specified implementation that follows an existing pattern in the repo. | A new endpoint, component, or button like an existing one; tests for behavior the plan defines; a refactor to a stated target |
  | **opus** | Judgment is the work. | Ambiguous or cross-cutting design, subtle logic (parsing, escaping, concurrency, security), debugging an unknown cause, anything the plan leaves open |

  Fable reviews plans and never builds a task. If a task needs opus only because it's vague, make the task more specific instead.

## 3. Review

Once the plan's save has succeeded, and not in the same step, spawn one reviewer subagent on the Reviewer model with the plan path and this brief:

> Find what the implementation plan at <path> overlooks, for the repo at <cwd>. The user asked for: <their request and answers in their own words, or the step or issue they pointed at>. Read the code the plan references. Look for: a Goal that isn't what the user asked for, or that no task's Done when proves; wrong assumptions about the existing code; missing tasks or edge cases; anything that would break what works today, or lose data; tasks whose Files overlap but aren't sequenced; Done-when checks that would pass with the feature broken; a much simpler way to reach the Goal.
>
> Report every such point, most severe first, including rare cases and ones you aren't sure of, and say which those are. For each, cite the plan section and the code path, and say what would go wrong if the plan were built as written. Leave out nitpicks, which wouldn't change how the result works: wording, style, model tiers, extra tests for what a check already proves, and nice-to-haves. If you find nothing, say that. Don't rewrite the plan.

Weigh each point yourself, because the reviewer can be wrong. Apply the points that hold, and list in the plan's `## Review notes` what you changed, what you rejected, and why.

## 4. Stop for approval

Show the user the plan path, the open questions from Assumptions, the task list as a compact table (id, name, model, depends on), the review points you rejected, and how to continue, in this order:
- **In a new session, which you recommend:** `/clear`, then `/dev-lead <plan path>`. The plan has what the build needs, and here the build would add to everything that planning has read.
- **Here:** "go ahead" builds it in this session. Say which way §5 will do that, `/dev-lead` with subagents on the tasks' Models, or you. They can also ask you to build it here on this session's model.

Say the plan is waiting for their approval, and don't start implementing. If the user answers the open questions before the build starts, move each answer into Decisions, adjust the tasks it changes, and show the changed tasks.

## 5. Build on approval

Start when the user approves the plan, or if they already said to build it without waiting for their OK. Approval doesn't answer an open question, so ask any that is left first. A session can't change its own model, so who builds depends on the tasks' Models:
- **The user asks you to build it here, or every task is on this session's model:** build it yourself in this session, the way the plan's Tasks section says.
- **Otherwise, or if the user asks for subagents:** start the `dev-lead` skill with the plan path, without asking again. It builds, checks and reports, so nothing below applies. If it isn't installed, build the plan yourself and say that the tasks' Models weren't used.

When you built it yourself and every task is done, run the plan's Checks and report their results. Say that the branch hasn't had a code review, and that `/code-review` gives it one, or `/simplify` for cleanups only. Don't review the branch yourself or have a subagent do it, unless the user or the repo's instructions ask for that.
