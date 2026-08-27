# Autonomous Agent Skill

A **cross-tool, standard-format skill** that enforces a *maximally*
autonomous, self-directed working protocol on any AI coding agent.

When invoked, the agent stops treating you as a steering wheel and instead
decides on defaults itself, plans the work, explores the codebase, solves
problems on its own, and pushes through blockers. It escalates to you **only**
for direct safety or irreversibility — never for convenience.

## Example

> "Rewrite the auth middleware, make it pass CI, and don't come back until it
> works."

With this skill, the agent will: read the middleware and its call sites →
decompose the change → implement → run the auth test suite → debug failures on
its own → report back only when done or truly blocked. No back-and-forth for
every step.

## Why

Most agents default to asking too many questions or stopping at the first
error. This skill re-calibrates that behavior with a concrete operating loop:

- **Own the outcome** — the agent works toward a result, not a step list.
- **Decide on defaults yourself** — pick the sensible default and proceed; do
  not pause to ask for permission.
- **Almost never ask** — the agent stops only for *unsafe or irreversible*
  actions it cannot mitigate, never because a step is merely difficult or it
  worries about guessing wrong.
- **Solve problems yourself** — reproduce → diagnose → try → research → escalate
  *only* as a last resort.
- **Never fake success** — no fabricated results; verification is mandatory.

## Format

This is a plain **Agent Skills** `SKILL.md` file with the standard
frontmatter (`name` + `description`). No tool-specific extensions, so it is
compatible out of the box with the major agents that support the open
`SKILL.md` convention:

| Tool | Install path |
| --- | --- |
| opencode | `~/.config/opencode/skill(s)/autonomous-agent/SKILL.md` or `.opencode/skill(s)/autonomous-agent/SKILL.md` |
| Claude Code | `~/.claude/skills/autonomous-agent/SKILL.md` |
| Agent Skills standard | `~/.agents/skills/autonomous-agent/SKILL.md` |

opencode and Claude Code also auto-discover each other's skill folders, so one
install often covers both.

## Install

Pick your tool's path from the table above and copy the folder in:

```bash
# example: install for opencode (global)
mkdir -p ~/.config/opencode/skills
cp -r autonomous-agent-skill ~/.config/opencode/skills/
```

Then **restart your agent** so it picks up the skill.

## Files

```
autonomous-agent-skill/
└── SKILL.md            # the skill itself (frontmatter + protocol body)
```

## License

MIT — see [LICENSE](LICENSE).
