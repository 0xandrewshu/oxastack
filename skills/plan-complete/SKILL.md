---
name: plan-complete
description: Close out a finished (or shelved) plan. Extracts its learnings and to-dos, offers a quick testing audit, summarizes it into its parent plan, embeds any context that code or docs depend on, then moves the plan out of the repo into a sibling archive folder named <repo>-plans and updates references to it. Use when a plan is done and ready to archive, or when asked to complete, close, shelve or archive a plan.
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

# Plan Complete

Closes out an implementation plan by:

1. Reviewing it for learnings (design decisions, gotchas, future to-dos)
2. Auditing its changes for testing opportunities
3. Adding a summary to the parent plan, or writing a follow-up doc when there's no parent
4. Marking the plan's status
5. Moving the plan out of the repo into the archive folder
6. Updating every reference to it

Plans live in the project's plans directory: the one its AGENTS.md or CLAUDE.md names, else
`plans/`. If the project has plan conventions (check AGENTS.md, CLAUDE.md, or `plans/AGENTS.md`)
that say where finished plans go, follow them instead of the archive folder below.

---

## THE ARCHIVE FOLDER

Finished plans leave the repo, so stale plans don't pollute code search, and go to a folder next to
the main checkout named after the repo with `-plans` added. For a repo at `~/src/todo-app`, it's
`~/src/todo-app-plans/`. Resolve it from the main checkout, so it's right from a worktree too:

```bash
COMMON=$(git rev-parse --path-format=absolute --git-common-dir)
WT=$(git config --file "$COMMON/config" core.worktree)
if [ -n "$WT" ]; then
  REPO_ROOT=$(cd "$COMMON" && cd "$WT" && pwd -P)    # submodule: core.worktree points at the checkout
elif [ "$(basename "$COMMON")" = .git ]; then
  REPO_ROOT=$(dirname "$COMMON")                     # usual case, from the main checkout or a worktree
elif [ "$(git rev-parse --path-format=absolute --git-dir)" = "$COMMON" ]; then
  REPO_ROOT=$(git rev-parse --show-toplevel)         # separate Git directory, in the main checkout
else
  REPO_ROOT=""                                       # separate Git directory, in a linked worktree
fi
```

If `REPO_ROOT` comes out empty, ask the user where the main checkout is and stop until
they answer. Then:

```bash
ARCHIVE="$(dirname "$REPO_ROOT")/$(basename "$REPO_ROOT")-plans"
mkdir -p "$ARCHIVE"
```

Its layout is flat:

```text
<repo>-plans/
  2026-11-03-search-autocomplete.md     archived plans, filename unchanged
  research/                             research write-ups that moved with a plan
  mocks/                                mockups that moved with a plan
  todos/                                follow-up docs for plans with no parent
```

Create the folder (and the subfolders, as needed) if it doesn't exist. It can be a plain folder or
its own git repo; when it's a git repo, commit what this skill adds there (PHASE 5).

When referring to files across the two, write paths from the folder name: `todo-app-plans/...` for
the archive and `todo-app/...` for the repo.

---

## TERMINOLOGY

- The plan template's section for deferred work is **`## Future to-dos`**. **TODO**, **todo** and
  **FUTURE TODO** mean the same thing.
- When extracting, look for every variation: `Future to-dos`, `TODO`, `FUTURE TODO`,
  `> **FUTURE TODO**`, inline todos, and so on.

---

## PHASE 1: REVIEW AND EXTRACT

1. **Read the plan in full**, looking for:
   - **Design decisions**: architectural choices and their rationale
   - **Gotchas and pain points**: issues hit and how they were resolved
   - **To-dos**: deferred work, under any of the names above
   - **Key files created or changed**
2. **Find the parent plan**, from the plan's **Origin** line. If there's none, note it for
   PHASE 3.
3. **Find references to this plan** (by its filename stem), across the whole repo:
   ```bash
   git grep --untracked -n -F -e "<plan-filename-stem>"
   ```

---

## PHASE 2: AUDIT FOR TESTING OPPORTUNITIES

Closing a plan is a natural checkpoint to look for tests worth adding. Keep it light: a quick
menu, then the user's choice. Don't let it block completion.

1. **Review the plan's aggregate changes.** Find the project's default branch
   (`git symbolic-ref --short refs/remotes/origin/HEAD`, else `main` or `master`), then:
   ```bash
   git diff --stat origin/<default-branch>...HEAD
   ```
   If the work already merged, use the commits the Work Log names instead.
2. **Pick candidates** that match these criteria. If the project has testing guidelines, use
   them too.

   | Criteria | Why it's worth testing |
   |----------|------------------------|
   | **Non-trivial business logic** | Complex calculations, transformations, edge cases |
   | **Pure functions (or easily made pure)** | Fast tests, no database or API mocking |
   | **Important features** | Billing, auth, data integrity: bugs are costly |
   | **Unlikely to change soon** | The test won't be thrown away by a rewrite |
   | **Has caused bugs before** | Regression protection |

   Skip simple CRUD, trivial pass-through functions, prototype code likely to change, and code
   where the test setup costs more than the test is worth.
3. **Present a numbered menu**:

   ```
   ## Testing Opportunities

   | # | File/Function | Criteria | Effort | Notes |
   |---|---------------|----------|--------|-------|
   | 1 | `suggest.ts:rankSuggestions` | Pure function, complex logic | Low | Fixture data exists |
   | 2 | `search_service.py:merge_results` | Data transformation | Medium | Needs the query split from the logic |
   | - | `routes.ts:suggestPath` | Simple string concat | - | Skip: trivial |

   Would you like to:
   A) Write tests now for any of these
   B) Add them as to-dos for later
   C) Skip: no testing needed for this plan
   ```
4. **Handle the choice.** A: write the tests, then continue. B: add them to the to-dos from
   PHASE 1 (`- [ ] Add tests for rankSuggestions: pure function, low effort`). C: continue.

---

## PHASE 3: SUMMARIZE TO THE PARENT (or write a follow-up doc)

### If the plan has a parent

Add a summary section to the parent plan:

```markdown
---

## Child Plan: <Plan Title>

**Plan**: `<repo>-plans/YYYY-MM-DD-plan-name.md`
**Status**: Completed YYYY-MM-DD
**Origin**: <why the child plan was started>

### Summary

<2-4 bullets of what was accomplished>

### Design Decisions

| Decision | Rationale |
|----------|-----------|
| <decision> | <why> |

### Gotchas & Pain Points

| Issue | Resolution |
|-------|------------|
| <issue> | <how it was fixed> |

### To-dos (from child plan)

| Item | Priority |
|------|----------|
| <to-do> | <priority> |
```

Then **gather the to-dos** at the bottom of the parent: merge them into its `## Future to-dos`
section (also accept a legacy `## TODOs` or `## FUTURE TODOs`), or create `## Future to-dos` at
the end if it has none. That keeps all outstanding work in one place for the next agent.

If the parent is already in the archive, still add the summary there.

### If the plan has no parent

If it has to-dos, write a follow-up doc to `$ARCHIVE/todos/YYYY-MM-DD-<plan-name>-followup.md`
(completion date), with a task summary table at the top:

```markdown
# <Original Plan Name>: Follow-up To-dos

**Origin**: `<repo>-plans/YYYY-MM-DD-plan-name.md`
**Created**: YYYY-MM-DD

## Task Summary

| # | Task | Priority | Effort | Status |
|---|------|----------|--------|--------|
| **<Category>** | | | | |
| 1 | <to-do> | High | Medium | Pending |
| 2 | <to-do> | Medium | Low | Pending |

---

## Summary

<what the original plan accomplished>

## Design Decisions (for reference)

| Decision | Rationale |
|----------|-----------|
| <decision> | <why> |

## Gotchas (for reference)

| Issue | Resolution |
|-------|------------|
| <issue> | <how it was fixed> |

---

## <Category>

### <To-do>

<detailed description>

**Priority**: High
**Effort**: Medium
**Origin**: <task reference from the original plan>
```

---

## PHASE 4: UPDATE THE PLAN'S STATUS

1. Add to the plan's header:
   ```markdown
   - **Status**: Completed YYYY-MM-DD
   ```
   For a plan that's being shelved rather than finished, write `Shelved YYYY-MM-DD` and a
   one-line reason. Shelved plans go to the same archive folder.
2. The plan is about to leave the repo, so rewrite its links to files that stay behind (code,
   docs, other active plans, artifacts left in place) as `<repo>/<path>`, for example
   `./search-ranking.md` becomes `todo-app/plans/search-ranking.md`. Links to other archived plans
   stay relative.

---

## PHASE 5: MOVE THE PLAN TO THE ARCHIVE

1. **Move the plan**, keeping its filename. The archive is outside the repo, so use a plain `mv`
   and let the deletion show up in the repo's git status, not `git mv`:
   ```bash
   mv "plans/<plan-name>.md" "$ARCHIVE/"
   ```
   If a file with that name is already in the archive, stop and ask; never overwrite it.
2. **Move the plan's artifacts that served only this plan**: files in `plans/research/` and
   `plans/mocks/` that start with the plan's filename stem go to `$ARCHIVE/research/` and
   `$ARCHIVE/mocks/`. Leave in place any that the repo's code or docs still link to. Check the
   other artifact folders (`tasks/`, `logs/`, `notes/`, `todos/`) for the stem too, and ask the
   user what to do with anything you find there.
Don't commit the archive yet: PHASE 6 still edits links in the files that just moved.

---

## PHASE 6: UPDATE REFERENCES

Once it moves, the plan is no longer searchable from the repo and may be pruned from the archive
later. So **any context the repo's code or docs depend on must be embedded where it's used before
the move.** Plan-to-plan references just get the new path.

1. **Sort the references** from PHASE 1:
   - In the plans directory: plan-to-plan references. Update the path.
   - Everywhere else (code, docs, AGENTS.md, CLAUDE.md, migrations, tests): embed the context.
2. **Embed context, don't just update the path.** Pull out what the reference relied on:
   - **Short (1–3 sentences)**: a comment at the reference.
     ```python
     # Suggestions are debounced at 150 ms: below that, the request rate doubled for no
     # visible gain in the load test.
     ```
   - **Medium (a paragraph)**: the file's module or header docs.
   - **Long (several paragraphs, tables)**: a new page in the project's docs, linked from the
     reference.
3. **Update plan-to-plan paths**:
   - `plans/<plan-name>.md` → `<repo>-plans/<plan-name>.md`
   - Research and mocks that moved with the plan → `<repo>-plans/research/<name>` and
     `<repo>-plans/mocks/<name>`, including the links inside the moved plan.
   - A path that crosses between the repo and the archive is written from the folder name, as
     plain inline code (`` `todo-app-plans/2026-11-03-search-autocomplete.md` ``), never as a
     Markdown link. A Markdown link resolves from the folder of the file that contains it, so
     `[x](todo-app-plans/...)` in `plans/a.md` would point at `plans/todo-app-plans/...`, which
     doesn't exist. If a reference was a Markdown link, turn it into inline code.
   - Links between files that are both in the archive (the moved plan and the research and mocks
     that moved with it) can stay Markdown links. Write each one relative to the file that
     contains it: from `<repo>-plans/<plan-name>.md`, a moved research file is
     `research/<name>`.
4. **Commit the archive side, if the archive is a git repo** (`git -C "$ARCHIVE" rev-parse` works),
   after the link updates above, so they're in the commit. Stage only the files this skill added
   or changed there (`git -C "$ARCHIVE" add -- <paths>`). If it isn't on its default branch, leave
   them uncommitted and say so in the summary; don't switch branches. If the archive is a plain
   folder, there's nothing to commit there.

---

## PHASE 7: SUMMARY

Print a summary:

```
Plan completed: <plan-name>

Actions:
  - Extracted N design decisions, N gotchas, N to-dos
  - Testing audit: <tests added for X | N testing to-dos logged | skipped>
  - <Added a summary to the parent plan <name> and merged its to-dos | Wrote follow-up doc <path> | No to-dos>
  - Archived: plans/<plan-name>.md → <repo>-plans/<plan-name>.md
  - Moved N research and mock files with it
  - Embedded context at N references, updated N plan links

Files changed:
  - <repo files: parent plan, files with embedded context, new tests>
  - <archive files>

Commits:
  - <repo>: <short sha> <title>
  - <repo>-plans: <short sha> <title> | not a git repo | left uncommitted because <reason>
```

---

## NOTES

- **Commit without asking.** Commit the repo side (plan removal, parent summary, reference
  updates) as `docs(plans): <plan name>, completed and archived to <repo>-plans` (or in the
  project's commit style), and the archive side as in PHASE 6. Never amend, rebase or push. If the
  project's AGENTS.md or CLAUDE.md says not to commit without asking, follow it.
- **Preserve all plan content.** Only add or update metadata and links; don't remove sections.
- **Use day-precision dates**: `YYYY-MM-DD`.
- **Always extract the to-dos**, into the parent or a follow-up doc, so they aren't lost in the
  archive.
- **Companion skills**: plans are written by `/plan-create`, which owns the template.
  `/plans-clean plans` finds stale plans and runs this skill on the nearly finished ones.
