---
name: pickup
description: Start a session by finding the work to resume, usually from the latest tmp/handoff-*.md written by /handoff plus the most recently changed plan, then play the context back to the user for confirmation before doing anything. Ends with recommended next steps, blockers, upcoming work, which handoff file it read, and numbered choices, formatted with highlighted labels and section banners. Use when the user types /pickup, or says "pick up where we left off", "resume", or "what were we working on?".
allowed-tools: Bash, Read, Grep, Glob
---

# Pickup

This only orients. Don't edit files, commit, or start a task until the user confirms.

Once they confirm, in a project that uses gad, start the task with `gad tasks start <plan>:<task>`. If it's refused
because the session you take over from had it, their confirmation is the go-ahead for `--take-over`. If some other session
has it, tell the user and ask.

## 1. Find the source

If the user named a handoff file, plan, or task (with the command or earlier in the
conversation), use that and skip to step 2. Otherwise gather candidates. Plans live in the
project's plans directory: use the one its AGENTS.md or CLAUDE.md names, else `plans/` if it
exists. With no plans directory, skip the plan lines and work from the handoff alone. Set
`PLANS` to the directory you chose, then run:

```bash
PLANS=plans                                           # or the directory AGENTS.md/CLAUDE.md names
ls tmp/handoff-*.md 2>/dev/null | sort -r | head -5   # handoffs, newest first by file name timestamp
ls "$PLANS"/*.md                                      # active plans
git log -n 30 --format='%h %cd %s' --date=iso --name-only -- "$PLANS/" | head -60   # commit dates
git status -sb && git log --oneline -5
{ git -c core.quotePath=false diff --name-only HEAD -- "$PLANS/" 2>/dev/null   # uncommitted edits
  git -c core.quotePath=false ls-files --others --exclude-standard -- "$PLANS/"; } |
  sort -u | while IFS= read -r f; do                                            # and when they were made
    [ -f "$f" ] && { stat -f '%Sm %N' -t '%Y-%m-%d %H:%M:%S' "$f" 2>/dev/null || stat -c '%y %n' "$f"; }
  done
```

Pick the newest handoff by its file name timestamp. Then pick the plan with the latest change,
taking the newest of: its last commit (the commit date, not the author date, since a rebased or
amended commit keeps its older author date), the modification time of its uncommitted edits, and
the handoff's mention of it. If the handoff and the latest plan change disagree (e.g. a plan was edited after the handoff
was written), go by the newer one and say so in the reply.

**In a project that uses gad**, also ask it what's in progress:

```bash
gad tasks list --status in_progress   # ⌛ tasks in every active plan
gad tasks next --dry-run              # each active plan's next task, and what it passed over
```

When no handoff names a plan, prefer a plan with a ⌛ task over the latest change; with several, the
latest changed of those. Keep `--dry-run`: without it, `tasks next` saves status updates, and this
skill only orients. Plans in gad may have no file: read one with `gad plans render <plan>`, and see when it last changed in
`gad plans list`. A worktree's database may hold only some of the plans, or none. So before choosing, read the Task List
for ⌛ rows in each plan file that gad doesn't list, and go by the file for those.

## 2. Read

Read the chosen handoff in full, then the plan's task list, the open tasks' details, and its
latest progress notes. Open the artifacts the handoff lists only as far as you need to confirm
what's next. Check the branch and recent commits against what the handoff claims.

## 3. Reply

Format the reply with highlighted labels, section banners, tables, and task IDs with short
names. If the project's AGENTS.md or CLAUDE.md names a style guide for agent messages, follow it,
and let it win where it disagrees with this skill. Keep it short enough to read in a minute.

Open with highlighted labeled lines, each label in inline code:

- `` `Plan:` ``: path, and X of Y tasks done; with no plan, `` `Goal:` `` and the handoff's
  objective in one sentence
- `` `Objective:` ``: 1-2 sentences
- `` `Status:` ``: what was last finished (commit hashes), and anything uncommitted or differing
  from the handoff
- `` `Needs from you:` ``: confirm or redirect before you start, plus any blocker only they can
  clear

Then add these sections, in this order, each under a 76-character banner (exactly 76 characters
inside the backticks), so the last lines show what's next and which source was used:

- `RECOMMENDED NEXT STEPS`: a table (Order, Task ID, Task name, What it involves, Waiting on) in
  the plan's next-task order (its own ordering rules if it has them, else the order listed)
- `BLOCKERS`: one line each, or "None." With gad, read `gad blockers list <plan> --open --kind user` and list each question
  and action by its B number (B1). One whose `status` is `not_ready` isn't the user's turn yet: say so.
- `UPCOMING WORK`: later tasks worth knowing about; leave the section out if there are none
- `SOURCE`: the handoff file used (or "no handoff found") and the plan file, and other handoffs
  you passed over, if any
- `YOUR CHOICES`: two to four numbered options, recommendation first: start the first
  recommended step, take another one, or redirect

Example (invented, to show the shape):

```markdown
`Plan:` plans/2026-11-03-search-autocomplete.md (3 of 5 tasks done)

`Objective:` Add autocomplete to the product search box, behind a feature flag.

`Status:` Last finished Task 2.1 (add the suggestions endpoint) in `a1b2c3d`. Tree is clean and matches the handoff.

`Needs from you:` confirm Task 2.2 (debounce the input) as the next step, or redirect.

## `####  RECOMMENDED NEXT STEPS  ##############################################`

| Order | Task ID | Task name             | What it involves                      | Waiting on                    |
|-------|---------|-----------------------|---------------------------------------|-------------------------------|
| 1     | 2.2     | Debounce the input    | Wait 200 ms after typing before fetch | Me                            |
| 2     | 3.1     | Test with the flag on | Run the end-to-end search tests       | Task 2.2 (debounce the input) |

## `####  BLOCKERS  ############################################################`

None.

## `####  SOURCE  ##############################################################`

- Handoff: `tmp/handoff-20261118_174210.md` (passed over `tmp/handoff-20261117_092003.md`, older)
- Plan: `plans/2026-11-03-search-autocomplete.md`

## `####  YOUR CHOICES  ########################################################`

- `Continue`
  - 1\. Start Task 2.2 (debounce the input) (my recommendation)
  - 2\. Start Task 2.3 (highlight matched text) instead
- `Redirect`
  - 3\. Pick up different work
```
