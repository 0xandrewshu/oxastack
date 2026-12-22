---
name: decisions
description: Explain, for a reader with no context, the decisions and actions your previous message asked for, so they can answer without scrolling back. Opens with a highlighted Needs from you line that counts the asks, then gives each decision in full form (Background, lettered Options, Recommendation, Affects, If you don't answer, Reversible?) and each action with exactly what to do, where, and what happens next, with a Terminology table under the decisions that explains every task ID, decision ID (such as D5), coined label, new feature and project-specific term the asks rely on. No project recap; for that, use /whereami. In a project that tracks plans with gad, also records each ask there, so it outlives the chat. Ends with a numbered Your Choices list. Use when the user types /decisions, or asks what you need from them, such as "what do you need from me?", "what does that option mean?", "I don't follow the question", "which should I pick?", "why do you need my approval?", or "what am I approving?". A general "what does that mean?" or "I don't follow" about a message with no ask is /whereami's job.
allowed-tools: Bash, Read, Grep, Glob
---

# Decisions

An agent's question tends to assume everything the agent just saw: the options it weighed, the
error it hit, the label it coined for a fix. The reader wasn't there. This skill rewrites only the
asks in the previous message (decisions and actions) so the reader can answer them on the spot.

It's narrow on purpose. It doesn't recap the project, the plan or the session; if the reader
needs that, it's `/whereami`. Give each ask one line of context at most beyond its own Background.

This is a rewrite, not new work. Don't edit files or carry on with the task. Reading files is only for
getting names and facts right, and the only thing to write is the asks themselves, in a project that
uses gad (Step 3). If the user passed text with the command, that's
the ask that confused them: give it extra depth, in the same format.

If the project's AGENTS.md or CLAUDE.md names a style guide for agent messages, read it before
writing and let it win where it disagrees with this skill. Otherwise the rules below are enough.

## Step 1: Work out the asks

Reread your previous message and the work behind it, then answer:

1. **What exactly am I asking for?** List every ask and sort it:
   - A **decision**: a choice only they can make, such as scope, a trade-off between options,
     or anything the project's AGENTS.md or CLAUDE.md says needs their call.
   - An **action**: something only they can do, or that needs their approval, such as a deploy
     or infrastructure change, a merge to a protected branch, a release, real spend, or a login.
     Note the environment: staging, production, or both.
2. **Is each one really theirs?** If the code, the docs or a sensible default answers it, drop
   it from the asks and say what you chose, in one line under `Status:`.
3. **What would they need to know to answer?** The background a newcomer lacks, what each
   option costs, what's blocked until they answer, and how hard it is to undo.
4. **Which tasks does each ask affect?** If there's a plan, open it and copy task IDs and names
   from its task list. Never from memory.

If there are no asks, say so in one line ("`Needs from you:` nothing; I was reporting status.")
and offer `/whereami` as the first choice.

## Step 2: Identify IDs and special terminology

An ask is only answerable if every reference in it resolves. A bare "2.3", a "D5", or a feature
name the reader has never seen leaves them stuck even when the rest is clear. Go through the asks
from Step 1 and list every reference the reader may not know:

- **Task IDs and phase numbers** (`2.3`, Phase 2B): look each up in the plan's task list.
- **Decision IDs** (`D5`): look each up where the plan records decisions (a Decisions section or
  its progress notes) and copy the question and what was decided.
- **Other IDs**: PRs, commits, deploy runs, plan files, config keys, other skills.
- **Labels coined during the work**, such as "the relink check" or "the fallback path".
- **New features or product terms** this work introduced, or that the reader hasn't seen yet.
- **Jargon and acronyms** specific to a tool or this project.

Then, for each:

1. **Name it inline every time it appears**, ID plus short name: "Task 2.3 (highlight matched
   text)", "Decision D2 (production rollouts start small)". Never a bare ID.
2. **Add it to the Terminology section** (Step 5) when the inline name isn't enough to answer the
   ask: say what it is in one plain sentence, and where it's defined.
3. **Replace a coined label with the plain thing** when you can, instead of defining it.
4. **If you can't find it, say so** in its row ("not in the plan's task list") rather than guess.

Leave out what any engineer knows (Git, a PR, staging vs. production). When in doubt, include it:
a short row costs less than a reader who can't answer.

## Step 3: Record them, in a project that uses gad

Skip this step unless the project already tracks its plans with [gad](https://github.com/0xandrewshu/gad) and
this work has a plan there. Don't set gad up, and don't mention it otherwise.

A question that exists only in the chat is lost when the session ends, and nothing in the plan shows what waits
on it. So record each decision as a question (kind `user_question`), and each action that an open task waits on
as an action (kind `user_action`). Follow the project's rules for filing them: its plan instructions, or the
"Questions and actions" section of `plan-conventions.md` beside the installed `/plan-create`, if there is one.
`gad blockers create --help` gives the fields and what a question's body needs.

- **Already filed** (`gad blockers list <plan> --kind user --open`): don't file it again, and don't reword it.
  Add what the reader is missing as a comment on it (`gad comments create`). If it already has an outcome, that's
  their reply or a request to clarify: handle it as the project's rules say instead of asking again.
- **Not filed:** try it with `gad blockers create --dry-run`, then file it, holding only the tasks that need the
  answer. Don't file small gaps that a default covers, or routine offers such as "shall I commit?".
- **When they answer,** record it as the outcome before acting on it. Add nothing they didn't say, and never
  answer one yourself.

The text you show and the text you file say the same thing. If you can't write to the plan, say so in the
`Needs from you:` line, and still explain the asks.

## Step 4: Write the top

```markdown
`Plan:` <repo-relative path to the plan> (<what the plan is about, in a few words>)

`Needs from you:` <count and list the asks in priority order: decisions, then actions>
```

If there's no plan, replace the `Plan:` line with `Goal:` and the user's ask in one sentence. Add a
`Status:` line between them only when it changes how they'd answer: you corrected an earlier
message, something is rolled back, or you dropped an ask because a default covered it.

## Step 5: Explain each ask

Under a `DECISIONS` banner, give each decision in full form: the question as a numbered,
highlighted label (one line, about ten words, answerable by picking an option), then:

- **Background:** written for someone with no context; define the terms the choice turns on.
- **Options:** lettered, each saying what it costs or risks in concrete terms (time, downtime,
  data, money, follow-up work).
- **Recommendation:** which option, and why.
- **Affects:** the tasks the answer blocks or changes, by ID and name.
- **If you don't answer:** what stays blocked, or which default you'll take and where you'll
  record it.
- **Reversible?** what changing your mind later would cost: a one-line change, a data migration,
  a published API, a deploy.
- **In the plan:** only when Step 3 recorded it: its number, such as Question B1.

Spend the depth on Background and Options.

Right under the decisions, a `TERMINOLOGY` banner holds every reference you collected in Step 2,
from the decisions and the actions alike, in the order they first appear:

| Term | What it means | Where it's from |
|------|---------------|-----------------|

- **Term** is the reference as the reader sees it, with its short name: "Decision D2 (production
  rollouts start small)".
- **What it means** is one plain sentence: what the task does, what the decision settled, what
  the feature or tool is. Not its history.
- **Where it's from** is a plan path and section, a doc, or "coined in this session".
- Leave the section out only when the asks have no references the reader could miss.

Under an `ACTIONS` banner, give each action as a numbered, highlighted label naming the action,
then:

```markdown
1. `Approve the staging deploy for Task 2.3 (highlight matched text)`
   - **Why you:** <why only they can do it, e.g. deploys need a maintainer's approval>
   - **What to do:** <exactly where to go and what to check or click>
   - **What it changes:** <the effect, and what could go wrong>
   - **Then I'll:** <what you'll do once it's done>
```

A rewrite with a single ask that fits on one screen can skip the banners.

## Step 6: End with your choices

A `YOUR CHOICES` list, numbered straight through, recommendation first, built from the asks:
answer each decision (with your recommendation spelled out, e.g. "1: B"), confirm an action is
done, go deeper on one ask, or `/whereami` for the bigger picture.

## Formatting

- **Labels** (`` `Plan:` ``, `` `Needs from you:` ``, each question, each choice group) go in
  inline code, so they stand out in the terminal. Use inline code for labels only.
- **Section banners** are a level-2 heading wrapped in inline code, with `#` filling it to exactly
  76 characters inside the backticks and the section name in capitals, as in the example. Copy
  them from the example so they line up.
- **Escape numbers in sub-bullets**: write `- 1\. Item`, or the terminal renders it as a nested
  list.
- **Align table columns** so the column markers line up.

## Stay faithful

Explaining an ask doesn't change it. Keep every caveat, failure and risk from the original, and
don't present a recommendation as more certain than it was.

## Example

Invented, to show the shape.

```markdown
`Plan:` plans/2026-11-03-search-autocomplete.md (adding autocomplete to the product search box, behind a feature flag)

`Needs from you:` 1 decision and 1 action: how widely to turn on the flag in Task 3.1 (enable the flag), and approve the staging deploy for Task 2.3 (highlight matched text).

## `####  DECISIONS  ###########################################################`

1. `Turn the flag on for everyone, or for 10% first?`
   - **Background:** the feature flag is a switch that shows autocomplete to some or all shoppers without a new deploy. Task 3.1 (enable the flag) turns it on in production. The suggestions endpoint has only seen staging traffic, so its speed under real load is unknown.
   - **Options:** A: everyone at once; if the endpoint is slow, every shopper's search box lags. B: 10% for a day, then everyone; the full rollout waits a day.
   - **Recommendation:** B, which follows Decision D2 (production rollouts start small). Staging answers in 50 ms, but production has 20 times the traffic.
   - **Affects:** Task 3.2 (remove the old search box) waits for it.
   - **If you don't answer:** I'll hold Task 3.1 and keep working on Task 2.2 (debounce the input).
   - **Reversible?** Yes, in seconds: turning the flag off needs no deploy.

## `####  TERMINOLOGY  #########################################################`

| Term                                          | What it means                                                                     | Where it's from         |
|-----------------------------------------------|-----------------------------------------------------------------------------------|-------------------------|
| Task 3.2 (remove the old search box)          | Delete the previous search component once autocomplete is live for everyone       | Plan, Phase 3           |
| Decision D2 (production rollouts start small) | New user-facing features go to a small share of users first unless one is urgent  | Plan, Decisions         |
| Feature flag                                  | A switch in the flag service that turns autocomplete on for a chosen share        | `docs/feature-flags.md` |

## `####  ACTIONS  #############################################################`

1. `Approve the staging deploy for Task 2.3 (highlight matched text)`
   - **Why you:** deploys to staging need a maintainer's approval in the CI pipeline.
   - **What to do:** open the pending deploy for commit `d4e5f6a` in the CI pipeline and approve it.
   - **What it changes:** suggestions on staging show the typed text in bold; if the highlighting breaks, they show raw markup instead.
   - **Then I'll:** check the highlighting on staging, then mark Task 2.3 (highlight matched text) done.

## `####  YOUR CHOICES  ########################################################`

- `Decide`
  - 1\. Answer decision 1 with B, 10% first (my recommendation)
  - 2\. Answer decision 1 with A, everyone at once
- `Act`
  - 3\. Tell me the staging deploy is approved
- `Zoom out`
  - 4\. `/whereami` for where the whole plan stands
```
