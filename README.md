# claude_routines_skill

Claude Code skill: a comprehensive guide to creating, configuring, and operating [Claude Code Routines](https://claude.com/claude-code) - saved Claude Code configurations (prompt + repos + connectors) that run automatically on a schedule, API call, or GitHub event.

## Install

```bash
cd ~/.claude/skills
git clone https://github.com/arrrgr/claude_routines_skill claude-code-routines
```

Then in Claude Code, invoke by mentioning Routines, `/schedule`, `/fire`, scheduled Claude Code tasks, or cloud automation with Claude.

## What's inside

- `SKILL.md` - main skill entry: routine structure, the three trigger types, safety rules
- `references/routine-vs-alternatives.md` - when to use a Routine vs `/loop`, CI, or Desktop scheduled tasks
- `references/triggers.md` - schedule, API, and GitHub trigger setup with examples
- `references/environments.md` - cloud environment, repo access, connectors, secrets
- `references/prompt-design.md` - writing prompts for unattended execution
- `references/github-setup.md` - wiring Routines to GitHub events
- `references/pitfalls.md` - common mistakes and how to avoid them

## License

MIT
