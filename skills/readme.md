# Skills

Each skill lives in `skills/<name>/SKILL.md`. Plans are markdown files in the project's plans directory
(often `plans/`), committed to git, so the skills need nothing beyond git. Copy the skill folders into your
agent's skills directory (for Claude Code, `.claude/skills/` or `~/.claude/skills/`):

```bash
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
rm ~/.claude/skills/readme.md
```

The plan skills call one another (for example, `plans-clean` runs `plan-complete`), so install them
all. If you only want some of them, `docs/plan-skills.md`, under "Setting them up in a project",
lists what each one needs.

## Plans

How these work together: `docs/plan-skills.md`.

### Basic lifecycle

| Skill | What it does | Skill file |
|---|---|---|
| `plan-create` | Research a task and write a structured implementation plan from the standard template. | [`plan-create/SKILL.md`](plan-create/SKILL.md) |
| `plan-complete` | Close a plan: extract its learnings, then move it to the sibling `<repo>-plans` folder. | [`plan-complete/SKILL.md`](plan-complete/SKILL.md) |

### Organization

| Skill | What it does | Skill file |
|---|---|---|
| `plan-spinoff` | Split work off into its own plan, or continue a plan that got too big in a fresh one. | [`plan-spinoff/SKILL.md`](plan-spinoff/SKILL.md) |
| `plan-consolidate` | Resequence a plan's remaining work into a sequel, or merge several plans into one. | [`plan-consolidate/SKILL.md`](plan-consolidate/SKILL.md) |

### Utilities

| Skill | What it does | Skill file |
|---|---|---|
| `plan-review` | Brief the user on a plan: status, what it touches, risks, and the open questions. | [`plan-review/SKILL.md`](plan-review/SKILL.md) |
| `update-tasks` | Add work the conversation agreed on that the plan doesn't track yet. | [`update-tasks/SKILL.md`](update-tasks/SKILL.md) |
| `plans-clean` | Sweep stale plans (`/plans-clean plans`) or delete merged, idle branches (`/plans-clean branches`). | [`plans-clean/SKILL.md`](plans-clean/SKILL.md) |

## Pull requests

| Skill | What it does | Skill file |
|---|---|---|
| `pr` | Commit the session's changes, push, and open or update a GitHub PR; optionally fix CodeRabbit and Semgrep review comments when the repo uses them. Needs `gh`. | [`pr/SKILL.md`](pr/SKILL.md) |
| `pr-review` | Brief the user on a branch, a range of commits or a PR, so they can trust it before pushing: change map, risks, privacy audit, rollout. | [`pr-review/SKILL.md`](pr-review/SKILL.md) |

## Session continuity

| Skill | What it does | Skill file |
|---|---|---|
| `handoff` | Write a short handoff note so a fresh session can pick up where this one left off. | [`handoff/SKILL.md`](handoff/SKILL.md) |
| `pickup` | Start a session from the latest handoff note and plan, and start the next step right away when nothing needs the user, else confirm first. | [`pickup/SKILL.md`](pickup/SKILL.md) |

## Communicating with the user

Message format: `guidelines/agent-communication-style.md`.

| Skill | What it does | Skill file |
|---|---|---|
| `whereami` | Re-orient a reader returning to the session, from the big picture down to now. | [`whereami/SKILL.md`](whereami/SKILL.md) |
| `decisions` | Explain the decisions and actions the last message asked for, for a reader with no context. | [`decisions/SKILL.md`](decisions/SKILL.md) |
