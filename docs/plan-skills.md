# Plan skills

How the plan skills fit together across a plan's life. They keep plans as markdown files.

A plan is a markdown file an
agent writes before multi-step work and keeps current while doing it: a task list with statuses
and priorities, a design per task, and a work log. The plan carries its own maintenance rules, so
any agent, in any session, can pick it up and keep going.

The rules a plan is written by (sections, status legend, task priority and placement, artifact
folders, size) live with the skill that writes plans: `skills/plan-create/plan-conventions.md`.

## The lifecycle

```text
  /plan-create ──► /plan-review ──► work the plan ──► /plan-complete ──► <repo>-plans/
                        ▲               │    ▲
                        │               │    └── /update-tasks   (track drift)
                        └───────────────┤
                                        ├──► /plan-spinoff       (split off independent work)
                                        ├──► /plan-spinoff replace (plan too big: continue in a new file)
                                        └──► /plan-consolidate   (resequence, or merge several plans)

  /plans-clean plans: periodic sweep that finds stale plans and closes, shelves or keeps them
  /handoff → /pickup, /whereami, /decisions: keep a human and the next session oriented
```

| Stage | Skill | What it does |
|---|---|---|
| Create | `/plan-create` | Researches the task, then writes `YYYY-MM-DD-<name>.md` in the project's plans directory (often `plans/`) from the standard template and commits it. Stops there: implementation is driven by the plan's own Task Update Workflow. |
| Review | `/plan-review` | Briefs the user on a plan as a design doc and an implementation plan: status, what it touches, risks, a privacy audit, missing mockups or migration sketches, open questions and the recommended task order. |
| Work | (the plan itself) | Each plan's embedded Task Update Workflow says how to update statuses, when a task counts as done (its verification passes), what goes in the Work Log, and how to pick the next task without asking. |
| Track drift | `/update-tasks` | Adds work the conversation proposed or agreed that the plan doesn't track yet, placed and prioritized by the conventions. |
| Split | `/plan-spinoff` | Starts a separate plan for work that should go on independently, linked back to its source. Moves tasks across only when asked. |
| Continue | `/plan-spinoff replace` | For a plan near the size limit: copies its open work into a new plan and leaves the old one frozen as the record. |
| Resequence or merge | `/plan-consolidate` | Starts a sequel when a design change reorders a plan's remaining work, or folds several related plans into one. |
| Close | `/plan-complete` | Extracts learnings and to-dos, summarizes into the parent plan, embeds context that code or docs depend on, then moves the plan to the archive folder. |
| Sweep | `/plans-clean plans` | Finds plans with no commits in two weeks, runs `/plan-complete` on nearly finished ones, and asks about the rest. `/plans-clean branches` does the same for merged branches. |

## Choosing between the restructuring skills

- **Some of the work should go on separately** (a different goal, owner or timeline):
  `/plan-spinoff`. The original plan stays as it is.
- **The plan is too big** (near about 100 KB): `/plan-spinoff replace`. Same tasks, same IDs, new
  file; the old plan is never edited again.
- **The order of the remaining work changed**, or **several plans should become one**:
  `/plan-consolidate`. It renumbers the carried tasks and updates the old plans to point at the
  new one. Don't use it just to shed size.

## How plans link to each other

- A plan started from another sets **Origin** to its source's path, and the source lists the new
  plan under **Related Plans**. `/plan-spinoff` and `/plan-consolidate` keep both sides of the
  link current. `/plan-spinoff replace` is the exception: it links only from the new plan to the
  old one, which stays frozen and is never edited.
- A sequel or replacement keeps its predecessor's date and first words plus a two-digit step
  number (`2026-11-03-search-autocomplete-02-flag-rollout.md`), so listing the plans directory
  shows the family together. Once a family has three or more plans, every one still in the plans
  directory carries a step.
- A plan's supporting files (research, long task designs, logs, notes, mockups) go in folders
  under the plans directory and start with the plan's filename stem, so
  `ls <plans directory>/*/<stem>-*` finds them all.

## The archive

Finished or shelved plans leave the repo, so stale plans don't pollute code search. They go to a
folder next to the main checkout named after the repo with `-plans` added: for a repo at
`~/src/todo-app`, it's `~/src/todo-app-plans/`. `/plan-complete` creates it if it's missing.

```text
<repo>-plans/
  2026-11-03-search-autocomplete.md     archived plans, filename unchanged
  research/                             research that moved with a plan
  mocks/                                mockups that moved with a plan
  todos/                                follow-up to-dos from plans with no parent
```

The archive can be a plain folder or its own git repo; when it's a git repo, the skills commit
what they add there. Links that cross between the repo and the archive are written from the folder
names (`todo-app/plans/...`, `todo-app-plans/...`). Before a plan moves, `/plan-complete` copies
any context the repo's code or docs relied on into those files, since the archived plan may be
pruned later.

## Keeping people and sessions oriented

These skills aren't plan-specific, but they read the active plan when there is one:

- `/handoff` writes `tmp/handoff-<timestamp>.md` naming the plan and the next task, and `/pickup`
  resumes a fresh session from it.
- `/whereami` catches a returning reader up on the session and where it sits in the plan.
- `/decisions` explains the decisions and actions the last message asked for.

Their message format is in `guidelines/agent-communication-style.md`.

## Setting them up in a project

1. Copy the skills into the project's or your user-level skills directory (for Claude
   Code, `.claude/skills/<name>/` or `~/.claude/skills/<name>/`). Copy each skill's whole folder,
   so `plan-create` keeps its `plan-conventions.md`. Some skills call others, so copy those too:

   | If you copy | Also copy |
   |---|---|
   | `plan-review` | `update-tasks`, `plan-create` |
   | `update-tasks` | `plan-create` |
   | `plan-spinoff` | `plan-create` |
   | `plan-consolidate` | `plan-create`, `plan-complete` |
   | `plans-clean` | `plan-complete`, `plan-consolidate`, `plan-create` |

   `plan-complete`, `handoff`, `pickup`, `whereami` and `decisions` call no other skill.
2. Optionally, copy `skills/plan-create/plan-conventions.md` to
   `plans/AGENTS.md`. Every plan skill
   looks there (and in AGENTS.md and CLAUDE.md) for project conventions, so this is also where to
   change them for one project: a different plans directory, a different list of things only the
   user may approve, a different size limit.
3. Each skill keeps the rules it needs inline, so the skills work without step 2. Where a
   project's own rules differ, the project's rules win.
