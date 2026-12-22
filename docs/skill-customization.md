# Customizing a skill for one repository

A skill installed globally (for Claude Code, in `~/.claude/skills/`) is generic on purpose. A
project-level skill with the same name would replace it entirely, so a repository that needs
something different should not copy the skill. Put the repository's specifics in a guideline file
instead, and the skill reads it.

## The convention

A skill named `<skill>` checks for `docs/guidelines/<skill>.md` in the repository it runs in, then
for a section about `/<skill>` in `AGENTS.md` or `CLAUDE.md`. If it finds one, it follows it
wherever it differs from the skill's defaults, and says so in its report. If it finds none, it uses
its defaults and never asks the user to create one.

Skills that support this say so in a "Project customization" section. Today: `pr`, `pr-review`.

## What the file may do

- **Add** steps, checks and commands the skill doesn't know about.
- **Replace** a default: the target branch, a title format, the test command, where plans live.
- **Not remove** a skill's safety rules (for example, `pr-review` never pushes, and `pr` never commits
  secrets). Each skill names its own limits.

## Format

Plain markdown, short, written for an agent with no context. Use only the headings you need. For `pr`:

```markdown
# /pr in this repository

## Target branch
PRs target `develop`, not the default branch.

## Commit and PR titles
Follow `docs/guidelines/git-commit-messages.md`.

## Before pushing
Run `make check`.

## Plan section
Read the plan with `<plan tool command>`, and list finished tasks and decisions.

## Review bots
CodeRabbit and Semgrep are used. Add the `skip-bots` label for `/pr basic`.

## Environment
Commands that touch the network need `export SSH_AUTH_SOCK=...` first.
```

This keeps repository- and tool-specific details (a plan tracker, an internal wrapper) in the
repository that uses them, so the shared skill stays free of third-party dependencies.
