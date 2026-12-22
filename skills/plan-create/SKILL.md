---
name: plan-create
description: Create a structured markdown implementation plan in the project's plans directory (often plans/) from the standard template, after researching the task. The plan carries its own maintenance rules (task statuses, verification before done, a Work Log, how to pick the next task), so it stays self-describing. Use when asked to create, draft, or scaffold a plan for multi-step work, instead of built-in planning mode.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

# Plan Create

Creates a new implementation plan from the standard template. Use this whenever the user asks to
create, draft or scaffold a plan. Prefer it over built-in planning mode, so the plan lands as a
structured, self-describing markdown file the next agent can pick up.

Plans live in the project's plans directory: the one its AGENTS.md or CLAUDE.md names, else
`plans/` (create it if needed). Read `plan-conventions.md` in this skill's directory before
writing: it holds the status legend, the task priority and placement rule, the artifact folders and
naming, and the size limit. If the project has its own plan conventions (check AGENTS.md,
CLAUDE.md, or `plans/AGENTS.md`), follow them where they differ. To close a plan when it's done,
use `/plan-complete`.

---

## PHASE 1: RESEARCH AND SCOPE

A plan's value is its **Task Breakdown**: a design document, not a stub. Before writing:

1. **Understand the task.** Read the relevant code, docs and any referenced plans, and find the
   real surface area.
2. **Surface unknowns and blockers.** Open questions, risky areas, dependencies, and the files an
   implementer will touch.
3. **Shape the phases.** Group the work into numbered phases (for example Backend, Frontend,
   Verify) with hierarchical task numbers (1.1, 1.2, 2.1). Give each task a priority: **High** for
   research, mockups and migrations (unknowns that can change the tasks after them), **Low** when
   optional (the plan's main objective doesn't need it), and **Medium** otherwise. Put the High
   tasks in Phase 1.
4. **Define verification per task.** How each task is confirmed done: a test, a CLI command, a
   browser check. This is required, because the Task Update Workflow gates ✅ on it.

If the task is underspecified, don't stop to ask before writing. Write the plan with sensible
defaults, record each one as an assumption under **Unknowns / blockers**, and list the scoping
questions in your reply. Ask first only when different readings would produce very different
plans.

---

## PHASE 2: WRITE THE PLAN FILE

1. **Filename**: `<plans dir>/YYYY-MM-DD-feature-name.md` (creation date, kebab-case name).
2. **Location**: directly in the plans directory. Active plans live there; `/plan-complete` later
   moves finished ones out to the archive folder (`<repo>-plans`, next to the repo).
3. **Fill the template below literally.** The structure and formatting matter and must stay
   consistent. Keep every section even when empty: some (Project Background, Additional Notes,
   Future to-dos) are blank until there's something to record.
4. **Copy the `## Task Update Workflow` and `## Future to-dos` blocks verbatim.** They're the plan's
   embedded maintenance rules, so it stays self-describing after it's archived, where no project
   conventions are loaded. If the project's AGENTS.md or CLAUDE.md lists the decisions and actions
   only the user can take, you may replace the list in the Workflow's last paragraph with it.

---

## PLAN TEMPLATE

```markdown
# <Plan Title>

<1–2 sentence objective.>

- **Created**: YYYY-MM-DD
- **Origin**: <parent plan path, or (none)>
- **Related Plans**: <comma-separated child / sibling plan paths, or (none)>

## Task Update Workflow

When you start, make progress on, or finish a task, update its status below. Status is one of:
⬜ TODO · ⌛ In Progress · ✅ Completed · ⏩ Skipped · ⏸️ Paused · 🚫 Blocked.

Only mark a task ✅ Completed once its **Verification** (defined in the Task Breakdown) has been
run and passes. A task isn't done until its verification passes.

After updating a task's status, append an entry to the **Work Log**, labeled with the task number,
capturing key learnings: problems, errors encountered, design decisions, tradeoffs made. A fix that
failed and was reverted goes in as a named non-fix ("Tried X: reverted, do not retry").

Then commit and start the next task without asking. Finish an in-progress task first, unless it's
waiting on something. Then take open tasks by priority, High first from any phase, then Medium,
then Low, highest in the Task List first. Skip a task that's paused, blocked, or waiting on what
its Brief comments name (`Waits on 2.1`). Stop only when the next task is blocked, or needs a
decision or action only the user can take: a product or UX choice with no approved mockup, real
spend, a push, merge or deploy, production access, an infrastructure change, or anything
destructive or hard to reverse. Fill small spec gaps with a sensible default and note it in the
Work Log.

## Task List

| # | Task | Status | Priority | Brief comments |
|---|------|--------|----------|----------|
|| **Phase 1: <name>** ||||
| 1.1 | <task> | ⬜ TODO | High | |
| 1.2 | <task> | ⌛ In Progress | Medium | |
|| **Phase 2: <name>** ||||
| 2.1 | <task> | ✅ Completed | High | |
| 2.2 | <task> | ⏩ Skipped | Low | reason for skip |

## Project Background

Context known *before* any work begins: background, links, and constraints provided up front.
Leave it blank if there is none yet.

## Task Breakdown

Implementation design doc, one entry per task (or per phase). For each, capture:

- **Design**: the approach taken, with decisions and tradeoffs.
- **Relevant files**: paths an implementer will touch or read.
- **Unknowns / blockers**: open questions, risks, dependencies.
- **Verification**: how to confirm the task is done (a test, CLI command, or browser check).

### Task 1.1 — <title>

**Design**: …
**Relevant files**: …
**Unknowns / blockers**: …
**Verification**: …

## Work Log

Task-keyed log. Append an entry each time a task's status changes.

### Task 1.1
- <what happened: errors hit, decisions made, tradeoffs>

## Additional Notes

Notes discovered *during* the work that don't fit elsewhere: additional evidence, links, or
findings surfaced while implementing. (Up-front context belongs in **Project Background**.)

## Future to-dos

When the user tells you to save a task for later (not in scope of this plan), add it here as a
checklist item.
```

---

## NOTES

- **Stop after writing the plan.** This skill produces the plan; implementation happens afterward,
  driven by the plan's own Task Update Workflow.
- **Commit the new plan without asking**, on its own, as `docs(plans): <plan name>, new plan for
  <goal>` (or in the project's commit style, if it has one), and give the short SHA in the report.
  The user reviews the committed plan, and changes they ask for are new commits: never amend,
  rebase or push. If the project's AGENTS.md or CLAUDE.md says not to commit without asking,
  follow it and leave the plan uncommitted.
- **Supporting files.** Long research, task designs, logs and mockups go in folders under the plans
  directory (`research/`, `tasks/`, `logs/`, `notes/`, `todos/`, `mocks/`), named with the plan's
  filename stem plus a suffix (`2026-11-03-search-autocomplete-research-suggestion-sources.md`),
  and linked from the plan. `plan-conventions.md`, Plan artifacts, has the full table.
