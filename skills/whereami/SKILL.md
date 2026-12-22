---
name: whereami
description: Re-orient a reader who just switched back into this session from other work and has lost the thread. Covers the whole session and its plan, not just the last message, and goes from the big picture down to now. Opens with highlighted Plan, Objective, Where we are, Just did and Needs from you lines, then a Project Map of phases with a you-are-here marker, what was just done (with commit SHAs), the open decisions in the full form /decisions uses, a Terminology table under them that explains every task ID, decision ID (such as D5), coined label, new feature and project-specific term the message relies on, the checkpoints ahead where the work will stop for the reader (review checkpoints, pushes, merges, deploys, infrastructure changes, real spend, phase ends), and a numbered Your Choices list. Use when the user types /whereami, or says "where are we?", "where am I?", "catch me up", "what were we doing?", "what's the big picture?", "so what's next?", or a general "what does that mean?" or "I don't follow" about a message with no ask in it. Also a good format for the message an agent writes when it stops on its own after a long stretch of work. For a fresh session resuming from a handoff file, use /pickup.
allowed-tools: Bash, Read, Grep, Glob
---

# Where am I

The reader is running several agents and just switched back to this window. They've forgotten
what the project is, how far along it is, what this session just did, and what's coming that needs
them. This skill answers all of that, from the big picture down to the current moment, so a
reader who stops after the top lines still knows where they are.

It differs from its neighbors:

- `/decisions` explains only the asks in the last message. `/whereami` includes those asks in the
  same full form, inside the bigger picture.
- `/pickup` resumes a fresh session from a `tmp/handoff-*.md` file. `/whereami` works from this
  session's own context and opens with the same lines, so the two read alike.

This only orients. Don't edit files or carry on with the task, with one exception: if the
project's AGENTS.md or CLAUDE.md says to commit work as you go and you find your own work
uncommitted, commit it first, so `Just did:` can give its SHA. Reading files and running
read-only git commands is for getting facts right. If the user passed text with the command,
that's what they're unsure about: give it extra depth.

If the project's AGENTS.md or CLAUDE.md names a style guide for agent messages, read it before
writing and let it win where it disagrees with this skill. Otherwise the rules below are enough.

## Step 1: Gather the facts

Read the facts back from the source, not from memory:

1. **The plan or plans** this session touched: the objective, the task list (IDs, names, status,
   phase) and the latest progress notes. If there's no plan, say what the work came from. In a
   project that uses gad, `gad tasks list --status in_progress` lists the ⌛ tasks in every active
   plan and `gad tasks next --dry-run` each plan's next one (`--dry-run` so it saves nothing). Use
   them to check you haven't missed a plan. This checkout's database may not hold every plan: for one
   of this session's plans that gad doesn't list, read its file's Task List and Work Log, and `git log
   --oneline -- <plan file>`. Only this session's plans belong in the message.
2. **What this session did**, from the conversation and from git:

   ```bash
   git status -sb && git log --oneline -15
   ```

   Match commits to tasks. Note anything uncommitted that isn't yours and anything that failed or
   was rolled back.
3. **What I was doing, or stopped for**, at the end of the session so far: mid-task, waiting on
   the reader, blocked, or done.
4. **The open asks**: only what's truly theirs to decide or do.
   - In a project that uses gad, read `gad blockers list <plan> --open --kind user` for each of this session's plans, and
     list each ask by its B number (B1). One whose `status` is `not_ready` isn't their turn yet: say so.
   - Sort each ask into a **decision** (a choice only they can make, such as scope, a trade-off,
     or anything AGENTS.md or CLAUDE.md says needs their call) or an **action** (something only
     they can do or must approve, such as a deploy, a merge to a protected branch, real spend, or
     a login; note the environment).
   - Drop any ask the code, the docs or a sensible default answers, and say what you chose.
   - For each one left, note what they need to know to answer, what's blocked until they do, and
     how hard it is to undo. Copy the task IDs it affects from the plan, never from memory.

   If `/decisions` is installed, its Step 1 covers the same ground in more detail.
5. **The checkpoints ahead**: the next points where the work will stop for the reader, in order.
   Take them from:
   - review checkpoints they asked for, or that a skill names
   - steps upcoming tasks will hit that need the reader: real spend, a push, PR, merge or deploy,
     an infrastructure change, production access, or anything the project's AGENTS.md or
     CLAUDE.md says to stop for
   - the end of the current phase, where batched questions come due

## Step 2: Identify IDs and special terminology

List every reference the message will use that the reader may not know, over everything it will
say, not only the asks: the project map, what was just done, the problem, the next steps and the
checkpoints. A reader who just switched back has forgotten more than the asks; a task ID, a
decision ID such as D5, or a feature name from an hour ago is exactly what they've lost. Look for:

- **Task IDs and phase numbers**, from the plan's task list.
- **Decision IDs**, from where the plan records decisions.
- **Other IDs**: PRs, commits, deploy runs, plan files, config keys, other skills.
- **Labels coined during the work**, new features, and project-specific jargon.

Name each one inline every time, ID plus short name: "Task 2.2 (debounce the input)". Never a
bare ID. Collect the ones whose inline name isn't enough for the `TERMINOLOGY` section (Step 4).
Replace a coined label with the plain thing when you can. If you can't find a reference, say so
rather than guess. Leave out what any engineer knows.

## Step 3: Write the top

The first lines go from wide to narrow. Each label in inline code:

```markdown
`Plan:` <repo-relative path to the plan> (X of Y tasks done)

`Objective:` <the project's goal in 1-2 sentences, for someone who forgot it>

`Where we are:` Phase N (<phase name>) of M, on Task N.N (<short name>): <in progress, waiting on you, blocked, or done>

`Just did:` <this session's work in one line, with short SHAs>

`Needs from you:` <count and list the asks: decisions, then actions; or "nothing; your choices are at the end">
```

- **Name every plan** the session touched, one `Plan:` line each.
- **Without a plan**, replace the `Plan:` line with `Goal:` (the user's ask in one sentence), let
  `Objective:` go, and make `Where we are:` the current step in plain words.
- **Correct yourself here.** If an earlier message was wrong, say so in `Just did:`, because the
  reader may already be acting on it.
- **Mention a mismatch.** Uncommitted changes you don't recognize, or a plan whose statuses don't
  match the commits, go in `Just did:` too.

## Step 4: The sections

In this order, each under a section banner, leaving out any that would be empty:

- `PROJECT MAP`: one row per phase, with a `👉` in the Status column for the current one:

  | Phase | Name | Tasks done | Status |
  |-------|------|------------|--------|

  Keep it to phases, not tasks. A plan with a single phase gets its tasks instead. Without a
  plan, leave the section out.
- `JUST DONE`: a table (Task ID, Task name, Outcome; without a plan, Step and Outcome), this
  session only, with the commit SHA in the Outcome. An outcome is a result, not "done": what
  changed, and how it was checked.
- `PROBLEM`: anything failed, blocked or rolled back, in plain words, then the exact error in
  code formatting.
- `DECISIONS` and `ACTIONS`: each ask in the full form from `/decisions` (decisions with
  Background, Options, Recommendation, Affects, If you don't answer, Reversible?; actions with
  Why you, What to do, What it changes, Then I'll).
- `TERMINOLOGY`: right under the decisions and actions, a table (Term, What it means, Where it's
  from) for every reference collected in Step 2, from any section, in the order they first
  appear.
- `UP NEXT`: a table (Order, Task ID, Task name, What it involves, Waiting on), three to five
  rows, in the plan's next-task order (its own ordering rules if it has them, else the order
  listed). Without a plan, drop Task ID and name each step by what it does. Waiting on is `Me`,
  `You: <decision or action>`, or another step.
- `CHECKPOINTS AHEAD`: where the work will next stop for the reader, in order:

  | Checkpoint | When | What you'll do |
  |------------|------|----------------|

  When is the task or event that brings it on, by ID and name. What you'll do is the action, with
  the environment. If none is coming before the plan ends, say "None before the plan ends."
- `YOUR CHOICES`: three to six numbered options, recommendation first: answer the decisions, take
  the actions, continue with the next task, go deeper on one part, or redirect.

## Formatting

- **Labels** go in inline code, so they stand out in the terminal. Use inline code for labels
  only.
- **Section banners** are a level-2 heading wrapped in inline code, with `#` filling it to exactly
  76 characters inside the backticks and the section name in capitals, as in the example. Copy
  them from the example so they line up.
- **Escape numbers in sub-bullets**: write `- 1\. Item`, or the terminal renders it as a nested
  list.
- **Align table columns** so the column markers line up.

## Stay faithful

Re-orienting doesn't change the facts. Keep every failure, skipped step and caveat, and don't
turn "should work" into "verified".

## Example

Invented, to show the shape.

```markdown
`Plan:` plans/2026-11-03-search-autocomplete.md (2 of 6 tasks done)

`Objective:` Add autocomplete to the product search box, behind a feature flag, then roll it out to all shoppers.

`Where we are:` Phase 2 (build) of 3, on Task 2.2 (debounce the input): failed on staging and reverted.

`Just did:` Task 2.1 (add the suggestions endpoint) in `a1b2c3d`, then tried Task 2.2 (debounce the input) and reverted it in `b2c3d4e`; nothing reached production.

`Needs from you:` 1 decision: how widely to turn on the flag in Task 3.1 (enable the flag).

## `####  PROJECT MAP  #########################################################`

| Phase | Name     | Tasks done | Status      |
|-------|----------|------------|-------------|
| 1     | Set up   | 1 of 1     | ✅          |
| 2     | Build    | 1 of 3     | 👉 current  |
| 3     | Roll out | 0 of 2     | Not started |

## `####  JUST DONE  ###########################################################`

| Task ID | Task name                    | Outcome                                                            |
|---------|------------------------------|--------------------------------------------------------------------|
| 2.1     | Add the suggestions endpoint | On staging in `a1b2c3d`; returns 10 matches in under 50 ms         |

## `####  PROBLEM  #############################################################`

The debounced input drops the last keystroke when someone types fast and presses Enter, so the search runs on an incomplete word and the end-to-end tests failed.

`Expected query "laptop", received "lapto"`

## `####  DECISIONS  ###########################################################`

1. `Turn the flag on for everyone, or for 10% first?`
   - **Background:** Task 3.1 (enable the flag) shows autocomplete to shoppers in production; the suggestions endpoint has only seen staging traffic.
   - **Options:** A: everyone at once; if the endpoint is slow, every shopper's search box lags. B: 10% for a day, then everyone; the full rollout waits a day.
   - **Recommendation:** B, which follows Decision D2 (production rollouts start small).
   - **Affects:** Task 3.2 (remove the old search box) waits for it.
   - **If you don't answer:** I'll hold Task 3.1 and keep working on Phase 2.
   - **Reversible?** Yes, in seconds: turning the flag off needs no deploy.

## `####  TERMINOLOGY  #########################################################`

| Term                                          | What it means                                                                     | Where it's from |
|-----------------------------------------------|-----------------------------------------------------------------------------------|-----------------|
| Task 3.2 (remove the old search box)          | Delete the previous search component once autocomplete is live for everyone       | Plan, Phase 3   |
| Decision D2 (production rollouts start small) | New user-facing features go to a small share of users first unless one is urgent  | Plan, Decisions |

## `####  UP NEXT  #############################################################`

| Order | Task ID | Task name              | What it involves                    | Waiting on      |
|-------|---------|------------------------|-------------------------------------|-----------------|
| 1     | 2.2     | Debounce the input     | Send any pending input on Enter     | Me              |
| 2     | 2.3     | Highlight matched text | Bold the typed text in suggestions  | Me              |
| 3     | 3.1     | Enable the flag        | Turn autocomplete on in production  | You: decision 1 |

## `####  CHECKPOINTS AHEAD  ###################################################`

| Checkpoint             | When                                    | What you'll do                                |
|------------------------|-----------------------------------------|-----------------------------------------------|
| Staging deploy         | After Task 2.3 (highlight matched text) | Approve the deploy in the CI pipeline         |
| End of Phase 2         | After Task 2.3 (highlight matched text) | Answer any batched questions                  |
| Production flag change | Task 3.1 (enable the flag)              | Confirm the share you picked in decision 1    |

## `####  YOUR CHOICES  ########################################################`

- `Decide`
  - 1\. Answer decision 1 with B, 10% first (my recommendation)
- `Continue`
  - 2\. Fix Task 2.2 (debounce the input) by sending any pending input on Enter
  - 3\. Skip Task 2.2 for now and start Task 2.3 (highlight matched text)
- `Redirect`
  - 4\. Go deeper on the Task 2.2 failure before deciding anything
```
