---
name: pickup
description: Start a session by finding the work to resume, usually from the latest tmp/handoff-*.md written by /handoff plus the most recently changed plan, play the context back to the user, and review whether the next step can start without them. If it can (one clear step, state matches the handoff, nothing waiting on the user, no risky action), it starts work right away; otherwise it says what stopped it and asks for confirmation first. Ends with recommended next steps, blockers, upcoming work, which handoff file it read, and numbered choices, formatted with highlighted labels and section banners. Use when the user types /pickup, or says "pick up where we left off", "resume", or "what were we working on?".
allowed-tools: Bash, Read, Grep, Glob
---

# Pickup

This orients, then decides whether the work can start without the user. Don't edit files, commit, or start a task
before step 3 says you may start on your own, or the user confirms.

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

## 3. Decide whether to start on your own

Start without asking only if every one of these holds. Note the first one that fails, if any: the reply names it.

- **One clear next step.** The handoff's next step (with gad, the task in progress, else the plan's next task) is a
  single concrete task, and the handoff and the plan agree on it. You chose the source without guessing: the handoff
  and a newer plan change don't disagree, and no other handoff or plan is as likely to be the one meant.
- **The state matches.** You're on the branch the handoff names, the commits it lists are there, and nothing is
  uncommitted that the handoff doesn't explain. No commit made after the handoff was written goes unexplained by the
  handoff or the plan: such a commit may have finished the step already.
- **Nothing waits on the user.** No open question or action for the user holds up the step (with gad, none in
  `gad blockers list <plan> --open --kind user` holds the task, whatever its status). The handoff doesn't say the user
  must decide, review or approve something first, and the step isn't a checkpoint where the plan or the project asks
  for a review.
- **No risky action.** The step doesn't itself need something the project's AGENTS.md or CLAUDE.md, the user's
  standing instructions or your own defaults reserve for the user: such as a push, a pull request, a merge, a deploy,
  a change to live infrastructure, production access, real spend, a message to a person, or deleting data you didn't
  create. Local work that leads up to such a step is fine: plan to stop before the step itself.
- **The user didn't ask only to look.** They didn't say "just show me", "don't start", or name other work.

If all hold, you'll start in step 5 after the reply. Otherwise, wait for the user to confirm.

## 4. Reply

Format the reply with highlighted labels, section banners, tables, and task IDs with short
names. If the project's AGENTS.md or CLAUDE.md names a style guide for agent messages, follow it,
and let it win where it disagrees with this skill. Keep it short enough to read in a minute.

Open with highlighted labeled lines, each label in inline code:

- `` `Plan:` ``: path, and X of Y tasks done; with no plan, `` `Goal:` `` and the handoff's
  objective in one sentence
- `` `Objective:` ``: 1-2 sentences
- `` `Status:` ``: what was last finished (commit hashes), and anything uncommitted or differing
  from the handoff
- `` `Needs from you:` ``: when you're starting on your own, "nothing: starting Task <ID> (<short name>) now;
  redirect any time". Otherwise, confirm or redirect before you start, why you didn't start on your own (the check in
  step 3 that failed, in plain words), and any blocker only they can clear

Then add these sections, in this order, each under a 76-character banner (exactly 76 characters
inside the backticks), so the last lines show what's next and which source was used:

- `RECOMMENDED NEXT STEPS`: a table (Order, Task ID, Task name, What it involves, Waiting on) in
  the plan's next-task order (its own ordering rules if it has them, else the order listed)
- `BLOCKERS`: one line each, or "None." With gad, read `gad blockers list <plan> --open --kind user` and list each question
  and action by its B number (B1). One whose `status` is `not_ready` isn't the user's turn yet: say so.
- `UPCOMING WORK`: later tasks worth knowing about; leave the section out if there are none
- `SOURCE`: the handoff file used (or "no handoff found") and the plan file, and other handoffs
  you passed over, if any
- `YOUR CHOICES`: two to four numbered options, recommendation first. When you're starting on
  your own: let it run, stop and take another step instead, or redirect. Otherwise: start the first
  recommended step, take another one, or redirect

Example (invented, to show the shape):

```markdown
`Plan:` plans/2026-11-03-search-autocomplete.md (3 of 5 tasks done)

`Objective:` Add autocomplete to the product search box, behind a feature flag.

`Status:` Last finished Task 2.1 (add the suggestions endpoint) in `a1b2c3d`. Tree is clean and matches the handoff.

`Needs from you:` nothing: starting Task 2.2 (debounce the input) now; redirect any time.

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
  - 1\. Let Task 2.2 (debounce the input) run (my recommendation)
  - 2\. Stop it and start Task 2.3 (highlight matched text) instead
- `Redirect`
  - 3\. Stop and pick up different work
```

## 5. Start, or wait

**Starting on your own:** right after the reply, in the same turn, start the task. In a project that uses gad, run
`gad tasks start <plan>:<task>` and follow the steps it prints. If it's refused because the session you take over from
has the task (the one the handoff hands over), the handoff is the go-ahead for `--take-over`. If some other session has
it, don't take it: tell the user and wait. Then work as the project's rules say, and stop where step 3 told you to.

**Waiting:** once the user confirms, start the same way. If the session you take over from has the task, their
confirmation is the go-ahead for `--take-over`. If some other session has it, tell the user and ask.
