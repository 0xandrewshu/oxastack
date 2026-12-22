# Plan conventions

Reference for `/plan-create` (`SKILL.md` in this directory): the rules a plan is written by. The
template in `SKILL.md` carries the parts a plan needs to stay self-describing; this file holds the
fuller rules behind them. If the project has its own plan conventions (check AGENTS.md, CLAUDE.md,
or `plans/AGENTS.md`), they win where they differ.

## Filename and sections

A plan lives directly in the project's plans directory (`plans/` by default) as
`YYYY-MM-DD-feature-name.md`, dated when the plan was created.

A plan has these sections: an objective and header (**Created**, **Origin**, **Related Plans**),
**Task Update Workflow**, **Task List**, **Project Background**, **Task Breakdown**, **Work Log**,
**Additional Notes**, and **Future to-dos**.

Every plan **embeds its own maintenance rules** (the `## Task Update Workflow` and
`## Future to-dos` blocks), so it stays self-describing after it moves to the archive, where no
project conventions are loaded.

## Status legend

| Emoji | Task meaning |
|-------|--------------|
| ⬜ | TODO: not started |
| ⌛ | In Progress: currently being worked |
| ✅ | Completed: finished **and verified** |
| ⏩ | Skipped: intentionally not done (note why), or moved to another plan (`Moved to <plan> Task N`) |
| ⏸️ | Paused: on hold by choice, or waiting out a period (a soak, a deadline, a deferred decision) |
| 🚫 | Blocked: can't start until another task, PR or outside dependency finishes |

## Task priority and placement

This is the one rule for prioritizing, placing and numbering tasks, and for choosing the next one.
`/plan-create`, `/update-tasks`, `/plan-review` and the plan's own Task Update Workflow all follow
it.

- **Priority.** Every task gets one in the Task List's Priority column:
  - **High**: research, mockups and migrations. They're unknowns that can change the tasks after
    them.
    - **Research** is a task whose output is an answer or decision that affects another task in
      this plan. A question that affects no task in this plan is an **exploration**, and is Low.
    - A **migration** here is a sketch, a migration that adds tables, columns or indexes, or the
      expand step of a change. A step that drops old tables or columns runs after the deploy that
      stops using them (expand/contract), so it's Medium, and so is a backfill.
  - **Low**: optional, meaning the plan's main objective doesn't need it.
  - **Medium**: every other task.
- **Choosing the next task.**
  1. Finish a ⌛ In Progress task first, unless it's waiting on something.
  2. Then take the open tasks by priority: High first, from any phase, then Medium, then Low.
     Within a priority, take the one highest in the Task List.
  3. Skip a task that's ⏸️ Paused or 🚫 Blocked, or that's waiting on something: another open task,
     the user, a review or a date. Its Brief comments say what (`Waits on 6.4`, `Waits on user
     review`, `Not before 2026-11-24`).
- **Placement.**
  - In a new plan, the High tasks go in Phase 1.
  - In a plan under way, a new task goes in a new phase at the end, unless an open task, merge or
    rollout step needs it done first (research, mockups and migrations always do).
  - When an open task needs it, put it in a new phase right before the first phase with an open
    task that needs it. Its Brief comments name that task (`Before 3.1`), and that task's Brief
    comments name the new one (`Waits on 2B.1`), since priority, not phase, decides the order.
  - When only a merge or rollout step that isn't in the Task List needs it, it goes in the new
    phase at the end, with `Before merge` or `Before rollout` in its Brief comments.
  - If a phase that was itself added for new tasks already sits at that spot and still has open
    tasks, add the task to it instead of making another.
  - Place a task anywhere else only when the user says so, and write the reason in its Brief
    comments. Never add a task to a phase whose tasks are all ✅ or ⏩.
- **Numbering.** Hierarchical numbers (1.1, 1.2, 2.1) keep tasks easy to cite ("do 1.1–1.3, skip
  1.4"). Never renumber existing phases or tasks. Give an inserted phase a label that sorts
  between its neighbours: after Phase 2 it's Phase 2B (tasks 2B.1, 2B.2), and the next one after
  that is 2C; between Phase 2 and 2B it's 2A; before Phase 1 it's Phase 0. Between two lettered
  phases, add a letter: between 2B and 2C it's 2BB, which leaves 2BA free. Between Phase 2 and 2A
  no label fits, so add the task to Phase 2A and order it with `Waits on`.

## Stopping for the user

The Task Update Workflow tells the agent to work through the plan without asking, and to stop
only when the next task is blocked or needs a decision or action only the user can take. If the
project's AGENTS.md or CLAUDE.md lists those, use its list. Otherwise they are: a product or UX
choice with no approved mockup, real spend, a push, merge or deploy, production access, an
infrastructure change, and anything destructive or hard to reverse. Small gaps in a task's spec
get a sensible default, noted in the Work Log.

## Work Log discipline

- Append an entry, keyed by task number, each time a task's status changes.
- **A fix that fails and gets reverted goes in as a named non-fix** ("Tried X: reverted, does not
  work, do not retry"), not silently discarded. Repeating a fix that already failed is the
  clearest sign of an agent not tracking its own history.
- **When resuming a plan, re-read the Task List and Work Log in full before acting.** A prior
  session may have removed, merged or renumbered tasks.

## Plan artifacts

The plan stays the single entry point. When a section outgrows the plan, or an artifact isn't prose
that belongs in it, move the detail to the matching folder under the plans directory. Only plans
(and a conventions file such as `AGENTS.md`) sit directly in `plans/`.

| Folder            | Overflow from       | Holds                                                       | Suffix                                                             |
|-------------------|---------------------|-------------------------------------------------------------|--------------------------------------------------------------------|
| `plans/research/` | Project Background  | Research write-ups, comparisons, evidence gathered up front | `-research-<topic>`                                                |
| `plans/tasks/`    | Task Breakdown      | Long task designs, decision records, manual playbooks       | `-task-<number>-<topic>`, `-decision-<topic>`, `-playbook-<topic>` |
| `plans/logs/`     | Work Log            | Long execution logs, run logs, captured command output      | `-log-<topic>`, or a skill's fixed suffix (`-run`)                 |
| `plans/notes/`    | Additional Notes    | Findings and evidence surfaced during the work              | `-notes-<topic>`                                                   |
| `plans/todos/`    | Future to-dos       | Deferred work too long for a checklist item                 | `-todos-<topic>`                                                   |
| `plans/mocks/`    | Task Breakdown (UI) | HTML mockups of UI changes                                  | `-mock-<topic>`                                                    |

### Naming

An artifact's filename starts with its plan's **exact filename stem**, the plan's filename without
`.md`, including the plan's date. Don't substitute the artifact's own date or shorten the name.
Then add the suffix from the table.

For the plan `plans/2026-11-03-search-autocomplete.md`:

```text
plans/research/2026-11-03-search-autocomplete-research-suggestion-sources.md
plans/tasks/2026-11-03-search-autocomplete-task-2.1-suggest-endpoint.md
plans/tasks/2026-11-03-search-autocomplete-decision-debounce-interval.md
plans/tasks/2026-11-03-search-autocomplete-playbook-flag-rollout.md
plans/logs/2026-11-03-search-autocomplete-log-load-test.md
plans/mocks/2026-11-03-search-autocomplete-mock-dropdown.html
```

This makes everything for one plan findable with `ls plans/*/2026-11-03-search-autocomplete-*`.

- **No plan yet**: pick the plan's filename stem first, and create the plan under that stem.
- **No plan at all** (for example a skill's run log): use `YYYY-MM-DD-<topic>-<suffix>`, dated when
  the artifact was created.

### Discipline

- **Link every artifact from the matching plan section** with a one-line summary of what it says.
  An unlinked file is an orphan.
- **Keep the outcome in the plan.** A task's status, the decision taken and any error that changed
  the approach stay in the plan; the artifact holds the supporting detail.
- **Record decisions when they're made**: what was chosen, the alternatives and why.
- **Write playbooks so a human can run them**: exact commands, the target environment, expected
  output, and how to stop or roll back. A playbook that outlives its plan moves to the project's
  docs or becomes a skill.
- **Put documentation you write during a plan in `plans/notes/` by default.** Only the few notes
  that stay useful long after the plan closes belong in the project's docs.
- **Never store secrets** in an artifact. Check captured output before saving it.
- **Give each folder a `.gitkeep`** so git keeps it when empty.

## Plan size

Keep a plan under about 100 KB, so an agent can read it whole. Some projects enforce a limit like
this with a pre-commit check; never get around one with `--no-verify` or by moving the plan to Git
LFS. Moving long Work Log entries or task designs into `plans/logs/` and `plans/tasks/` helps, but
a plan that keeps growing needs a replacement made with `/plan-spinoff replace`.
