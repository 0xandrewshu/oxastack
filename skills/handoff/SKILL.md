---
name: handoff
description: Write a short handoff note to tmp/handoff-YYYYMMDD_HHMMSS.md so a fresh agent can pick up this session's work where it left off. Names the active plan and relevant artifacts, then covers the objective, what just finished, what's next, and pitfalls, under highlighted labels and section banners. Use when the user types /handoff, or asks to "hand off", "write a handoff", or "save context for the next agent".
allowed-tools: Bash, Read, Write
---

# Handoff

Context is usually nearly full when this runs, so work from what you already know. Don't research
or re-read files. The only command to run is the one in step 1, plus, in a project that uses gad and with no task in
progress, `gad tasks next <slug> --dry-run`. Write the note in one pass.

1. Run `git status -sb; git log --oneline -5 2>/dev/null; date +%Y%m%d_%H%M%S`. Use that
   timestamp in the file name. In a repository with no commits yet, `git log` prints nothing;
   say so in the note instead of listing commits.
2. Write `tmp/handoff-<timestamp>.md` at the repo root with the template below. The next agent has
   none of your context, so give full repo-relative paths and URLs, and refer to tasks by plan task
   ID plus a short name. Skip any section with nothing to say, and leave out the narrative of how
   you got here.
3. Reply with just the file path, on one highlighted line: `` `Handoff:` tmp/handoff-<timestamp>.md ``.

The note is formatted to scan quickly: the top lines carry highlighted labels in inline code, and
each section opens with a 76-character banner (exactly 76 characters inside the backticks, section
name in capitals). Copy the banners from the template as they are. If the project's AGENTS.md or
CLAUDE.md already names a style guide for agent messages, follow that instead, but don't go
looking for one: the template is enough.

```markdown
# Handoff: <short topic>

`Plan:` `plans/<file>.md`, or with gad the plan's `<slug>` (Task <ID> (<short name>)), or "none"

`Branch:` <branch>, <clean, or what's uncommitted>

`Artifacts:` one per line below: plan files, research notes, mockups, published artifact URLs,
logs, screenshots. One stored in gad goes by its label (`<slug>:note-1`)
- <artifact>

## `####  OBJECTIVE  ###########################################################`

<1-3 sentences: the high-level goal>

## `####  JUST FINISHED  #######################################################`

- <done items, with commit hashes; say what's verified and what isn't>

## `####  NEXT  ################################################################`

1. <the concrete next step, with files and commands; for plan work, the next task by the plan's own ordering rules, or the first open task; with gad, the task in progress, else what `gad tasks next <slug> --dry-run` gives>

## `####  PITFALLS  ############################################################`

- <dead ends already tried, gotchas, decisions the user made that must not be reopened>
```
