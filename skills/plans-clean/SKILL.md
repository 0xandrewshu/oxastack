---
name: plans-clean
description: Periodic cleanup, by entity type. `/plans-clean branches` lists local git branches untouched for more than 12 days and already merged into the default branch, then asks before deleting them. `/plans-clean plans` sweeps the plans directory for stale plans (no git activity in 2+ weeks), runs /plan-complete on ones ~90%+ done, asks keep/shelve/delete for the rest, handles plans paused partway, and moves orphaned research and mocks to the `<repo>-plans` archive folder. Use when the user types /plans-clean, or asks to clean up branches, plans, stale plans, or the plans directory.
argument-hint: <branches|plans>
allowed-tools: Bash, Read, Edit, Write, Glob, Grep, AskUserQuestion, Skill
---

# Plans Clean

Cleans up one kind of entity per run. The first argument is the type:

| Type | What it cleans | Section |
|------|----------------|---------|
| `branches` | merged, untouched local git branches | [Type: branches](#type-branches) |
| `plans` | stale and paused plans, orphaned research and mocks | [Type: plans](#type-plans) |

If the argument is missing or isn't one of these, ask which type with `AskUserQuestion`; don't
guess. Run only the section for the chosen type.

---

# Type: branches

Lists **local** branches that are more than 12 days old and already merged into the project's
default branch, then asks before deleting any. It never touches remote branches (`origin/*`) and
never pushes.

## STEP 1: FIND CANDIDATES

Detect the default branch (call it `$base`): the target of `origin/HEAD`, falling back to `main`,
then `master`.

```bash
base=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
[ -n "$base" ] || for b in main master; do
  git show-ref -q --verify "refs/heads/$b" || git show-ref -q --verify "refs/remotes/origin/$b" && base=$b && break
done
base_ref=refs/heads/$base                  # the ref to check ancestry against
git show-ref -q --verify "$base_ref" || base_ref=refs/remotes/origin/$base
```

If none of these exists, ask the user which branch to treat as the base. `$base` is the branch
name, used to exclude the branch itself; `$base_ref` is what merges are checked against. It's the
local branch when there is one, else `origin/$base`, so a clone without a local default branch
still finds candidates.

Read today's date from context and compute the cutoff 12 days back. A candidate must satisfy
**all** of these:

- Its last commit is older than the cutoff.
- It is merged into `$base`: `git merge-base --is-ancestor <branch> "$base_ref"`.
- It isn't `$base`, `main` or `master`.
- It isn't checked out in any worktree (including this one).

```bash
cutoff=$(date -d '12 days ago' +%s 2>/dev/null || date -v-12d +%s)   # GNU, then BSD/macOS
wt=$(git worktree list --porcelain | sed -n 's|^branch refs/heads/||p')
git for-each-ref --sort=committerdate --format='%(committerdate:unix)|%(committerdate:short)|%(objectname)|%(refname:lstrip=2)' refs/heads |
  while IFS='|' read -r ts d tip b; do
    [ "$ts" -lt "$cutoff" ] || continue
    case "$b" in "$base"|main|master) continue;; esac
    printf '%s\n' "$wt" | grep -qxF -- "$b" && continue
    git merge-base --is-ancestor "refs/heads/$b" "$base_ref" && echo "$d  $tip  $b"
  done
```

## STEP 2: SHOW THE LIST

Show the candidates as a table (last commit date, branch, whether an `origin/<branch>` still
exists). Also report, without listing, how many other branches are older than 12 days but **not**
merged into `$base`, and how many are skipped for being worktree branches.

"Merged" means an ancestor of `$base`. Squash-merged or rebased-and-merged PRs don't count, so
some landed branches won't show up. Don't try to detect those here; mention it once if the
unmerged count is large, and offer a `gh pr list --state merged --head <branch>` check on request.

If there are no candidates, say so and stop.

## STEP 3: ASK, THEN DELETE

Ask with `AskUserQuestion`, as a multiSelect listing the candidates. Options are capped at 4, so
when there are more than 4 candidates, split them into batches of up to 4 and ask one multiSelect
question per batch. Delete only what the user selects.

Keep each candidate's tip SHA from Step 1. The user may take a while to answer, so immediately
before deleting a branch, re-check that its tip is unchanged and that it is still an ancestor of
`$base`. Skip it, and say so, if either check fails. Then force-delete it: `git branch -d` would
refuse whenever `origin/<branch>` still exists and differs, and the ancestor check already proves
no commits are lost.

```bash
[ "$(git rev-parse --verify "refs/heads/$b")" = "$tip" ] &&
  git merge-base --is-ancestor "refs/heads/$b" "$base_ref" &&
  git branch -D "$b"
```

## STEP 4: REPORT

List what was deleted (with the SHA each pointed at, so it can be recovered with
`git branch <name> <sha>`) and what was kept. Don't delete unmerged branches, `backup/*`
branches that aren't merged, or anything remote, even if asked in passing; say that's out of scope
for `/plans-clean branches`.

---

# Type: plans

Sweeps the project's plans directory (the one its AGENTS.md or CLAUDE.md names, often `plans/`;
the examples below use `plans/`) for stale plans (no git activity in 2+ weeks) and either closes
them out via `/plan-complete` (if they're essentially done) or asks the user what to do with them
(if not). This is `/plan-complete` applied across a batch, with a triage step in front for plans
that aren't actually finished. If the project has no plans directory, say so and stop.

Plans that got more than halfway and then paused can stay in `plans/` indefinitely. Phase 5
summarizes them and offers, per plan, to archive it, consolidate its open tasks into a themed
plan, or keep it.

It then sweeps `plans/research/` and `plans/mocks/`. Those files should exist only while they
support an active plan in `plans/`. Once they don't, they move to the archive (Phase 6).

If the project has plan conventions (check AGENTS.md, CLAUDE.md, or `plans/AGENTS.md`), follow
them where they differ from this skill. Otherwise, the rules this skill relies on are:

- Active plans sit directly in `plans/` as `YYYY-MM-DD-<name>.md`. Each has a `## Task List`
  table with one status marker per task: ⬜ TODO, ⌛ In Progress, ✅ Completed, ⏩ Skipped,
  ⏸️ Paused, 🚫 Blocked.
- Finished or shelved plans move **out** of the repo to the **archive folder**: a sibling of the
  main checkout named `<repo>-plans`, flat, filename unchanged. For a repo at `~/src/todo-app`,
  that's `~/src/todo-app-plans/`. Research and mocks go to `<repo>-plans/research/` and
  `<repo>-plans/mocks/`. A shelved plan gets a `**Status**: Shelved YYYY-MM-DD` line in its
  header instead of going to a separate subfolder.
- Paths that cross between the repo and the archive are written from the folder name
  (`todo-app/plans/...`, `todo-app-plans/...`), since relative links can't cross.

Resolve the archive folder the worktree-safe way, from the main checkout, and create it if it's
missing:

```bash
COMMON=$(git rev-parse --path-format=absolute --git-common-dir)
WT=$(git config --file "$COMMON/config" core.worktree)
if [ -n "$WT" ]; then
  MAIN_ROOT=$(cd "$COMMON" && cd "$WT" && pwd -P)    # submodule: core.worktree points at the checkout
elif [ "$(basename "$COMMON")" = .git ]; then
  MAIN_ROOT=$(dirname "$COMMON")                     # usual case, from the main checkout or a worktree
elif [ "$(git rev-parse --path-format=absolute --git-dir)" = "$COMMON" ]; then
  MAIN_ROOT=$(git rev-parse --show-toplevel)         # separate Git directory, in the main checkout
else
  MAIN_ROOT=""                                       # separate Git directory, in a linked worktree
fi
```

If `MAIN_ROOT` comes out empty, ask the user where the main checkout is and stop until
they answer. Then:

```bash
ARCHIVE="$(dirname "$MAIN_ROOT")/$(basename "$MAIN_ROOT")-plans"
mkdir -p "$ARCHIVE"
```

This skill decides, per plan, whether to hand off to `/plan-complete` or ask the user, then acts
on that decision. `/plan-complete` owns closing and archiving a single plan.

---

## PHASE 1: FIND STALE PLANS

1. List all `*.md` plans directly in `plans/` (exclude `AGENTS.md`, `CLAUDE.md` and `README.md`).
2. For each, find its most recent commit touching it:
   ```bash
   git log -1 --format=%cd --date=format:%Y-%m-%d -- plans/<file>
   ```
   - If a plan has **no commits yet** (freshly created, untracked or uncommitted), treat it as
     active, not stale.
   - If a plan has **uncommitted changes** (`git status --porcelain -- plans/<file>` prints
     anything), treat it as active too, however old its last commit is: someone may be editing it
     now.
3. **Stale** = last commit touching the file is more than 14 days before today (read the actual
   current date from context; don't hardcode).
4. Anything not stale is out of scope for Phases 2–4. Skip it silently there. Phase 5 has its own
   test for which plans to look at.

## PHASE 2: CLASSIFY EACH STALE PLAN

For each stale plan, count its tasks:

- **With a `## Task List` table**: count rows by status marker (⬜ ⌛ ✅ ⏩ ⏸️ 🚫). ✅ and ⏩
  count as done.
- **Playbook-style, with checkboxes and no table**: count ticked `- [x]` boxes as done, against
  all boxes.
- **Neither** (no countable tasks): classify it **needs a decision**, show `—` in the Done
  column, and in Phase 4 summarize what the plan covers instead of its task counts.

- **~90%+ of tasks are ✅ Completed or ⏩ Skipped** → **auto-complete** candidate.
- **More than 50%, but under ~90%** → **paused partway**, handled in Phase 5.
- **50% or less** → **needs a decision** from the user.

Before touching anything, show the full batch as a summary table so the user sees the whole
sweep up front (invented example):

```
| Plan | Last activity | Done | Classification |
|------|---------------|------|-----------------|
| 2026-11-03-search-autocomplete.md | 2026-11-09 | 12/12 (100%) | auto-complete |
| 2026-11-05-dark-mode-toggle.md | 2026-11-10 | 6/9 (67%) | paused partway |
| 2026-11-06-csv-export.md | 2026-11-11 | 2/8 (25%) | needs decision |
```

Then work through it plan by plan.

## PHASE 3: AUTO-COMPLETE CANDIDATES

For each plan classified **auto-complete**, hand it to `/plan-complete` rather than
re-implementing any of its phases here. That skill owns the full close-out workflow (extract
learnings, testing audit, summarize to parent, move to the archive folder, update references):

```
Skill(skill="plan-complete", args="<plan-filename>")
```

Before handing it off, list the plan's tasks that are still open (⬜ ⌛ ⏸️ 🚫, or unticked boxes).
`/plan-complete` carries only the plan's `## Future to-dos`, so an open task would otherwise reach
the archive under a "Completed" header with nothing tracking it. If there are any, ask once for
the plan, naming each task: carry them into the plan's `## Future to-dos` (so `/plan-complete`
moves them to the parent or a follow-up doc), mark them ⏩ dropped, or downgrade the plan to
"paused partway".

Task-count percentage is a heuristic, not a substitute for reading the plan. If a plan clears
the 90% bar on raw count but a quick read shows what's left is actually load-bearing (e.g. the
one open task is a blocker, not a trailing skip), downgrade it to "paused partway" instead of
auto-completing it.

## PHASE 4: PLANS THAT NEED A DECISION

For each stale plan classified **needs a decision** (paused-partway plans wait for Phase 5),
summarize its tasks (done/total, what's still outstanding; see Phase 2 for plans with
none), then ask via `AskUserQuestion`:

- **Keep**: leave it in `plans/` untouched; still active or intentionally paused.
- **Archive (shelve)**: hand it to `/plan-complete`, saying it is shelved, not finished. It adds
  `**Status**: Shelved YYYY-MM-DD` to the header and moves the plan to the archive folder,
  filename unchanged.
- **Delete**: remove the plan file outright. This is a real `rm`, not a move. Plans are normally
  worth keeping as execution history, so confirm the irreversibility in your response before
  deleting, even though the user already chose "Delete" from the menu.

Ask **one plan at a time**. Don't batch multiple plans into a single `AskUserQuestion` call,
since the context needed to decide differs per plan. Apply each decision immediately after the
answer rather than collecting all answers first, so a mistake on a later plan can't undo work
already confirmed on an earlier one.

## PHASE 5: PLANS PAUSED PARTWAY

Run this after Phases 3–4, so it only sees plans still in `plans/`. It covers plans that started
and then seem to have stopped, whether or not they're old enough to count as stale.

### Step 1: Find the paused plans

A plan is **paused partway** if all of these are true:

- More than 50% of its tasks are ✅ or ⏩. For playbook-style plans, count ticked `- [x]` boxes
  against all boxes.
- No commit has touched it in the last 3 days.
- It has no uncommitted changes (`git status`); someone may be working on it now.

### Step 2: Check the open tasks against git and GitHub

Plan statuses go out of date, so don't report them unchecked. Use whatever evidence the
repository has:

- **With a remote** (`git remote` lists one, usually `origin`): fetch it, with a time limit where
  one is available (`timeout 60 git fetch origin`; stock macOS has no `timeout`, so run plain
  `git fetch origin` there), and look on `origin/$base` (the default branch, detected as in
  [Type: branches](#type-branches)).
- **Without one**: look on the local `$base` branch instead.
- **With GitHub** (`gh repo view` works): also check `gh pr list`/`gh pr view`, including any
  related repos the plan names. Otherwise, skip the PR check.

If a check can't run (no remote, no network, `gh` missing or not signed in), say so once and call
the tasks it would have confirmed **unconfirmed**; don't stop the sweep. Keep this read-only, and
don't touch live cloud accounts or other remote infrastructure. Call anything that depends on
those **unconfirmed** too.

### Step 3: Summarize

Show every paused plan before asking anything. Group the open tasks by what the work is about and
what it waits on, not by source plan, and propose a theme for each plan (invented example):

```
| Plan | Last activity | Done | Still open | Waiting on | Done but not marked | Proposed theme |
|------|---------------|------|------------|------------|---------------------|----------------|
| 2026-11-05-dark-mode-toggle.md | 2026-11-10 | Phases 1–3 of 4 | 4.1: contrast review (human); 4.2: docs | Design review | 3.2 (PR #42 merged) | UI polish |
| 2026-11-07-settings-page-cleanup.md | 2026-11-12 | 9/13 (69%) | 5.2: remove old flag; 6.1: changelog | — | 4.1 (PR #45 merged) | UI polish |
```

Give each open task's number and short name, and say who it's for (human or agent).

If no plan is paused partway, skip this phase silently.

### Step 4: Ask, one question per plan

Use `AskUserQuestion` with one question per plan, up to 4 questions per call. Each question must
name the plan, its done count, its open tasks and its proposed theme, because the summary table may
be off screen. The options are:

- **Archive**: archive it and keep none of its open tasks.
- **Consolidate**: archive it, and move its open tasks into a themed plan.
- **Keep**: don't touch it: no archive, and its tasks aren't grouped anywhere.

A plan with no open tasks gets only Archive and Keep.

### Step 5: Archive the plans marked Archive

First mark each task Step 2 confirmed as done ✅, citing its evidence in the Brief comment and a
Work Log entry. Then mark each row still open ⏩ with
`Dropped when archived on YYYY-MM-DD; not carried forward`, and run
`/plan-complete` on the plan. Skip its follow-up extraction: no follow-up doc and no tasks added
to a parent plan. Its other steps still apply, including removing live references.

### Step 6: Consolidate the plans marked Consolidate

Group these plans into one or more themed target plans, using the Step 3 themes and any change the
user asked for. A plan alone in its theme gets its own new plan holding only its open tasks.

For each theme, hand off to `/plan-consolidate` in Merge mode. It owns the procedure: correcting
source statuses, the themed filename, which context to carry, ⏸️ vs 🚫, waits and deadlines,
pointing the sources at the new plan, removing live dependencies, archiving, and verifying.

```
Skill(skill="plan-consolidate", args="merge theme=<theme> fate=archive <plan-a.md> <plan-b.md> ...")
```

Pass along what this sweep already settled, so `/plan-consolidate` doesn't ask again:

- Every source's fate is **Archive**, because that is what Consolidate means here.
- The statuses Step 2 confirmed, with their evidence.

## PHASE 6: SWEEP RESEARCH AND MOCKS

Run this after Phases 3–5: archiving plans is what usually orphans these files. Unlike plans,
they're classified by what they support, not by git age.

### Step 1: Inventory

List every file under `plans/research/` and `plans/mocks/`, recursing into subdirectories. Skip
the folders' own instruction and placeholder files (`AGENTS.md`, `README.md`, `.gitkeep`), which
stay, and anything untracked or uncommitted (`git status`); it's work in progress. A mock's
`<name>.html` + `<name>.md` pair counts as one item.

### Step 2: Find what each file supports

- **Active plans**: a `plans/*.md` links it (by path or filename), or its own header
  (`Parent`, `Related plan`, `Origin`) names a plan still in `plans/`.
- **Live links in the repo**:
  `git grep --untracked -n -F -e '<filename>' -- . ':!plans/research' ':!plans/mocks'` across docs,
  `AGENTS.md`, `CLAUDE.md`, `.claude/` and code. `--untracked` also catches new, uncommitted files
  that link it. Check the matched path, not just the basename: a research file and a doc can
  share one.
- **Archived plans only**: its links come from `$ARCHIVE`, or its header names a plan that's now
  archived there. A plan that's merely gone from `plans/` (e.g. deleted in Phase 4) doesn't count;
  with nothing else supporting it, the file is an orphan.

### Step 3: Classify

| Class | Meaning | Action |
|-------|---------|--------|
| **Supports an active plan** | an active plan links it, or its header names one | keep; skip silently |
| **Done** | supports only archived plans; nothing live in the repo links it | archive, no prompt |
| **Orphan** | no plan, active or archived, and no live link in the repo | ask (Step 5) |
| **Standing reference** | no active plan, but the repo's docs or code link it | ask (Step 6) |

Before moving anything, show every item that isn't "supports an active plan" (invented example):

```
| File | Last commit | Supports | Linked from | Class |
|------|-------------|----------|-------------|-------|
| research/2026-11-03-search-autocomplete-research-suggestion-sources.md | 2026-11-08 | archived search-autocomplete | — | done |
| research/caching/2026-11-04-response-cache-notes.md | 2026-11-06 | — | — | orphan |
| research/2026-10-20-rate-limit-options.md | 2026-10-22 | — | AGENTS.md, docs/api.md | standing reference |
```

### Step 4: Archive "done" items

Archive them straight away (procedure below).

### Step 5: Ask about orphans

Ask with a multiSelect `AskUserQuestion` listing each orphan and a one-line description:
selected → archive, unselected → keep. Options are capped at 4, so when there are more than 4
orphans, split them into batches of up to 4 and ask one multiSelect question per batch (up to 4
questions per call). A batch prompt is fine here, unlike plans, because each item's context fits
in a sentence. Mention how recently each was committed: a new orphan may be
groundwork for a plan that doesn't exist yet. When an archived orphan ends with next steps or
"possible follow-ups", also write them to `$ARCHIVE/todos/YYYY-MM-DD-<name>-followup.md`.

### Step 6: Ask about standing references

Ask per item:

- **Keep**: leave it where it is. This is the usual answer when live docs depend on it.
- **Move to the project's docs** (often `docs/`): it's a standing reference, not plan support.
  Move it and update every link to it.
- **Archive**: only after embedding what each linking doc or file needs at its own call site,
  since the archive is outside the repo and its links won't resolve there.

### Archive procedure

1. **Destination**: `$ARCHIVE/research/` or `$ARCHIVE/mocks/` (create with `mkdir -p`).
2. **Name**: keep the filename unchanged.
   - Flatten subdirectories: `research/caching/x.md` → `$ARCHIVE/research/x.md`.
   - Keep a mock pair together under matching names.
   - Check that the destination doesn't exist. On a clash, stop and ask the user.
3. **Move** with plain `mv`, not `git mv` (it leaves the repo).
4. **Rewrite references** in both the repo and the archive. Turn `<repo>/plans/research/<file>`
   and `plans/research/<file>` (and the `mocks/` equivalents) into
   `<repo>-plans/research/<file>`.
   - Archived plans often carry the `<repo>/plans/...` form, since `/plan-complete`
     qualifies these paths with the folder name.
   - A Markdown link with a relative target (`](../../plans/research/...)`) can't cross from the
     repo into the archive. Make it a plain code path.
   - Leave bare sibling filenames between files that moved together.
   - Leave historical mentions of a file's even-older location alone.
5. **Verify**:
   - Nothing in the repo or the archive still names an old path.
   - Every `<repo>-plans/(research|mocks)/` path mentioned in either exists.
   - The folders' instruction or `.gitkeep` files stay, so `plans/research/` and `plans/mocks/`
     remain even when everything in them is archived.

## PHASE 7: SUMMARY

Report what happened to every stale plan found in Phase 1, every paused plan from Phase 5, and
every research/mock item that wasn't "supports an active plan":

```
Plan sweep (stale > 14 days, as of YYYY-MM-DD):

Auto-completed (via /plan-complete):
  - plan-a.md → <repo>-plans/plan-a.md

Needs-decision plans:
  - plan-b.md → kept in plans/
  - plan-c.md → shelved to <repo>-plans/plan-c.md
  - plan-d.md → deleted

Paused plans:
  - plan-e.md, plan-f.md → consolidated into plans/YYYY-MM-DD-<theme>.md, archived (next wait: <date>)
  - plan-g.md → archived to <repo>-plans/plan-g.md (2 open tasks dropped)
  - plan-h.md → kept in plans/ (3 open tasks)

Research and mocks:
  - research/foo.md → <repo>-plans/research/foo.md (done: archived plan X)
  - mocks/bar.{html,md} → <repo>-plans/mocks/ (orphan, user chose archive)
  - research/baz.md → kept (standing reference: docs/x.md)

Commits:
  - repo: <short sha> <title>
  - archive: <short sha> <title> [or "plain folder, files moved only"]

No stale plans found. [only if Phase 1 found none]
```

---

## NOTES

- **Commit without asking**, unless the project's AGENTS.md or CLAUDE.md says otherwise.
  `/plan-complete` already commits its own moves; do the same for any Phase 4 delete, Phase 5
  consolidation and Phase 6 moves in the repo. If the archive folder is its own git repo, also
  commit the files this skill added there and the existing archive files whose references it
  rewrote (Phase 6), staging only those paths (`git -C "$ARCHIVE" add -- <paths>`); if it's a
  plain folder, the files are just moved. List the
  short SHAs in the summary. Never amend, rebase, switch branches or push.
- **Staleness is about git activity, not filename date**: a plan created weeks ago but edited
  yesterday is still active and stays out of scope for this sweep.
- **90% is a starting heuristic, not a rule**: always sanity-check what's actually left before
  auto-completing.
- **Staleness applies to plans, not research or mocks**. Those are judged by whether they
  support an active plan (Phase 6), however recently they were edited.
- **This skill moves plans, research and mocks, and rewrites references to them**. Phase 5 may
  also edit comments that cite a moved plan. It never changes behavior, so there's no build/test
  step. Verify by confirming files ended up where expected and that no link dangles.
- **Companion skills**: `/plan-create` authors plans, `/plan-complete` closes or shelves a single
  plan, `/plan-consolidate` carries open tasks into a new plan; this skill is a batch triage layer
  in front of `/plan-complete` and `/plan-consolidate` for plans that went stale or paused.
