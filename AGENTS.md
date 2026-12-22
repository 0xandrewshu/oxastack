# AGENTS.md

## What lives here

Reusable tools for working with coding agents, mainly skills under `skills/<name>/SKILL.md`. Each skill must
work in any repository, not only the one it was first written for. The plan skills keep plans as markdown
files and must not depend on any third-party tool. A skill may add steps for a tool such as a plan tracker,
as long as they apply only in projects that already use it and the skill works fully without it.

## Conventions

- One skill per directory: `skills/<kebab-case-name>/SKILL.md`, with `name` and `description`
  frontmatter. The description says what the skill does and when to trigger it.
- Write instructions for an agent that has none of your context: plain language, full
  repo-relative paths, no references to past conversations.
