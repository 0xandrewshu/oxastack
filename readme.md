# oxastack

Reusable tools for working with coding agents such as Claude Code and Codex: skills that give an
agent a repeatable way to plan multi-step work, hand it off between sessions, and report back to
you in messages you can read quickly. Everything here is written to work in any repository.

## What's here

| Path | What it is |
|---|---|
| [`skills/`](skills/readme.md) | Agent skills, one per folder. Index with one line per skill: `skills/readme.md`. |
| [`docs/plan-skills.md`](docs/plan-skills.md) | How the plan skills fit together across a plan's life, from creation to archive. |
| [`docs/repo-init.md`](docs/repo-init.md) | Steps to set up a new repository with these skills and an `AGENTS.md`. |
| [`guidelines/agent-communication-style.md`](guidelines/agent-communication-style.md) | How an agent should write status updates, reviews, and questions for a human who is switching in from other work. |
| [`AGENTS.md`](AGENTS.md) | Rules for agents working in this repo. |

The skills need nothing beyond git: plans are markdown files in your repository.

The skills fall into three groups:

- **Plans**: `plan-create`, `plan-review`, `update-tasks`, `plan-spinoff`, `plan-consolidate`,
  `plan-complete`, `plans-clean`. An agent writes a plan before multi-step work, keeps it
  current while working, and archives it when done.
- **Session continuity**: `handoff`, `pickup`. Save where a session left off and resume it in a
  fresh one.
- **Communicating with you**: `whereami`, `decisions`. Re-orient you when you come back to a
  session, and explain what the agent is asking you to decide.

## Install

Skills are plain folders, so installing one means putting its folder where your agent looks for
skills.

**Claude Code.** Copy the skill folders into `~/.claude/skills/` (every project) or
`.claude/skills/` in one repository (that project only):

```bash
git clone https://github.com/0xandrewshu/oxastack.git
mkdir -p ~/.claude/skills
cp -R oxastack/skills/* ~/.claude/skills/
rm ~/.claude/skills/readme.md
```

To pick up updates with `git pull` instead of copying again, symlink each skill instead of
running the `cp` line above:

```bash
ln -s "$PWD/oxastack/skills/handoff" ~/.claude/skills/handoff
```

If you already copied a skill, `ln` would put the link inside the copy, not replace it. Move the
copy aside first (`mv ~/.claude/skills/handoff ~/.claude/skills/handoff.bak`), carry over any
local edits you made to it, then create the link.

**Other agents.** Any agent that supports `SKILL.md` skills can use these folders; check its
documentation for the skills directory. For an agent without skill support, paste the body of a
`SKILL.md` into its instructions file (such as `AGENTS.md`), and copy the other files in that
skill's folder into the project too (for example, `plan-create` reads its `plan-conventions.md`
before it writes a plan). Then change the skill's references to those files so they name where
you put them.

Some skills call each other (for example, `plan-review` calls `update-tasks`, and `plans-clean`
calls `plan-complete`), so install the whole plans group together.

**Communication guide.** To have agents follow `guidelines/agent-communication-style.md` in a
project, copy it into that project and point to it from the project's `AGENTS.md` or `CLAUDE.md`.

## Use

Type a skill's name as a slash command, or ask for it in plain words; each skill's `description`
lists the phrases that trigger it.

```text
/plan-create add CSV export to the reports page
/plan-review                      # brief me on the current plan: status, risks, open questions
/handoff                          # context is nearly full; save state for the next session
/pickup                           # in the new session: resume from the latest handoff
/whereami                         # I've been away; what's going on?
```

A typical cycle: `/plan-create` writes `plans/YYYY-MM-DD-<name>.md` and commits it.
`/plan-review` briefs you before you approve the work. The agent works through the plan and
updates it as it goes. When the context window fills up, `/handoff` and `/pickup` carry the work
into a new session, and `/plan-complete` archives the plan when it's done. See
`docs/plan-skills.md` for the full lifecycle and when to use each restructuring skill.

## What difference it makes

- **Work survives the session.** Plans and handoff notes live in files, so a new session, a
  different agent, or a teammate can continue without the original conversation.
- **Less re-explaining.** The plan holds the decisions, task status, and work log, so you don't
  repeat them every time context is lost.
- **Faster reviews of agent output.** Messages lead with what the agent needs from you and keep
  detail for later, so you can act after reading the first few lines.
- **A tidy repo.** Finished plans move to an archive folder next to the repo, so they don't clutter
  code search.

## License

MIT. See [`LICENSE`](LICENSE).
