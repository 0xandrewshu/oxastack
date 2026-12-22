# Setting up a new repo for coding agents

Steps to give a new repository agent skills and an `AGENTS.md`. An agent can follow them: ask the
user to make the choices marked **Choose**, and don't make them yourself.

Set these to your own paths first, in the same shell as the commands below:

```bash
REPO=path/to/new-repo
SKILLS_REPO=path/to/skills-source   # a git repo of skills, such as a clone of this one
SKILLS_DIR=skills                  # the skills folder inside it (some projects use .claude/skills)
PREFS=path/to/preferences           # optional: your AGENTS.md core and topic files
```

## 1. Initialize the repository

```bash
git init -b main "$REPO"
```

## 2. Copy the skills

**Choose** the source and the skills. If more than one repo has a skill of the same name, the
copies may differ, so name the one to use.

| Group | Skills |
|---|---|
| Plans (install together, because they call each other) | `plan-create`, `plan-complete`, `plan-spinoff`, `plan-consolidate`, `plan-review`, `update-tasks`, `plans-clean` |
| Session continuity | `handoff`, `pickup` |
| Communicating with the user | `whereami`, `decisions` |
| Pull requests, if your source has them (this repo doesn't) | `pr`, `pr-review` |

This copies what's committed on the source's `main` branch, whatever is checked out there. Change the list to
the skills you chose:

```bash
mkdir -p "$REPO/.claude/skills"
for s in plan-create plan-complete plan-spinoff plan-consolidate plan-review update-tasks \
         plans-clean handoff pickup; do
  git -C "$SKILLS_REPO" archive "main:$SKILLS_DIR" "$s" | tar -x -C "$REPO/.claude/skills"
done
```

A local `main` can be behind its remote. Check whether that changes any skill:

```bash
git -C "$SKILLS_REPO" diff --stat main origin/main -- "$SKILLS_DIR"
```

## 3. Write AGENTS.md

Keep the instructions in `AGENTS.md`, and don't add a `CLAUDE.md`.

If you keep your preferences as a core `AGENTS.md` plus one file per topic in `agents/`, list the
topic files with a line on what each says. **Choose** which to add and which to cut. Leave out a
planning file when the plan skills already cover planning.

Join the core and the chosen files. Replace the example names in the loop, and check first that
`$REPO/AGENTS.md` doesn't exist, because this overwrites it:

```bash
{
  cat "$PREFS/AGENTS.md"
  for m in verification git; do echo; cat "$PREFS/agents/$m.md"; done
} > "$REPO/AGENTS.md"
```

Without preference files, write `AGENTS.md` by hand.

## 4. Check and commit

```bash
cd "$REPO"
git status --short -uall
```

Read what you're about to commit, and check it for secrets and private details, especially if the
repo may become public. Then commit.
