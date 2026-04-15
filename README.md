# integration-monitor-skill

Claude Code skill for building self-healing integration monitoring routines with [Claude Code Routines](https://claude.com/claude-code).

Detects, diagnoses, and auto-fixes failures in API integrations, CRM syncs, webhook pipelines, and data flows - without human intervention.

## Install

```bash
cd ~/.claude/skills
git clone https://github.com/alchemail/integration-monitor-skill integration-monitor
```

Then in Claude Code, invoke with `/integration-monitor` or mention monitoring/self-healing integrations in chat.

## What's inside

- `SKILL.md` - main skill entry (workflow, safety rules, pitfall callouts)
- `references/prompt-template.md` - the full monitoring prompt with self-check and escalation rules
- `references/pitfalls.md` - 9 pitfalls to avoid when building monitoring routines
- `references/trigger-guidance.md` - cron frequency tradeoffs by plan tier
- `references/environment-vars.md` - env var reference by service type with security rules

## Background

Companion to the guide: *How to Build Self-Healing Integrations with Claude Code Routines* by Artur Grishkevich (Alchemail).

## License

MIT
