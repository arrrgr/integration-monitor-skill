---
name: claude-code-routines
description: "Guide to creating, configuring, and operating Claude Code Routines. Use this skill whenever the user wants to set up a Routine, schedule a Claude Code task, automate work on Anthropic's cloud infrastructure, or build workflows with schedule/API/GitHub triggers. Also use when the user mentions /schedule, /fire, claude.ai/code/routines, scheduled Claude Code tasks, cloud automation with Claude, or asks how to run Claude Code autonomously on a schedule. Covers routine creation, the three trigger types, cloud environments, connectors, daily run limits, safety rules, and common pitfalls."
---

# Claude Code Routines

A guide to creating, configuring, and operating Claude Code Routines: saved Claude Code configurations (prompt + repos + connectors) that run automatically on a schedule, API call, or GitHub event, on Anthropic's cloud infrastructure.

Routines launched in research preview on April 14, 2026. Behavior, limits, and API surface may change.

## When to Use Routines

Routines fit unattended, repeatable work tied to a clear outcome. Good fits:

- Scheduled work (nightly backlog grooming, weekly docs drift checks, hourly health monitoring)
- Event-driven work (PR review on open, deploy verification after CD pipeline finishes)
- Alert-triggered work (diagnose a Sentry alert, triage a PagerDuty incident)

Poor fits:

- Interactive work that needs you in the loop (use regular Claude Code sessions)
- Tasks that need local file access (use Desktop scheduled tasks instead)
- Quick polling inside an open session (use `/loop` instead)

See `references/routine-vs-alternatives.md` for the full decision matrix.

## The Three Parts of a Routine

Every routine has three components:

1. **Prompt**: what Claude should do on each run. Must be fully self-contained because the routine runs autonomously with no approval prompts.
2. **Repositories and connectors**: what Claude has access to. Repos are cloned fresh at the start of every run from the default branch.
3. **One or more triggers**: when the routine fires. A single routine can combine schedule, API, and GitHub triggers.

## Prerequisites

- Pro, Max, Team, or Enterprise plan
- Claude Code on the web enabled
- GitHub connected via the Claude GitHub App or `/web-setup` (see `references/github-setup.md`)
- The connectors the routine will need (Slack, Linear, Google Drive, etc.) already configured in Settings > Connectors

## Creating a Routine

Three paths. All three write to the same cloud account.

### Path 1: Web UI (most flexible)

1. Go to [claude.ai/code/routines](https://claude.ai/code/routines) and click **New routine**
2. Name it descriptively (e.g., "Nightly: Backlog groomer")
3. Write the prompt (see `references/prompt-design.md` for what a good prompt looks like)
4. Select the model in the prompt input's model selector
5. Add one or more GitHub repositories. Each is cloned fresh on every run.
6. Select a cloud environment (see `references/environments.md`)
7. Add at least one trigger (see `references/triggers.md`)
8. Review connectors. All your connected MCP connectors are included by default - remove any the routine doesn't need.
9. Click **Create**

### Path 2: CLI (fastest for scheduled routines)

From any Claude Code session:

```
/schedule
```

Or pass a description directly:

```
/schedule daily PR review at 9am
```

Claude walks you through the same fields the web form collects.

**CLI limitation:** `/schedule` creates schedule-triggered routines only. API and GitHub triggers must be added via the web UI afterward.

CLI management commands:
- `/schedule list` - see all routines
- `/schedule update` - edit a routine (including custom cron expressions)
- `/schedule run` - trigger a routine immediately

### Path 3: Desktop app

Open the **Schedule** page, click **New task**, choose **New remote task**. "New local task" creates a Desktop scheduled task (runs on your machine), not a routine.

## Triggers

### Schedule triggers

Preset frequencies in the web UI: hourly, daily, weekdays, weekly. For custom cron expressions (e.g., every 2 hours, every 6 hours, first of each month), create with a preset and then run `/schedule update` in the CLI to set the exact cron.

- Minimum interval: **1 hour**. Expressions more frequent than this are rejected.
- Times are entered in your local timezone and converted automatically.
- Runs may start a few minutes late due to stagger. The offset is consistent per routine.

### API triggers

Each routine gets its own `/fire` endpoint and bearer token. Use this to wire Claude Code into alerting systems, CD pipelines, internal tools.

1. Edit the routine in the web UI
2. Under **Select a trigger**, click **Add another trigger** and choose **API**
3. Copy the URL, then click **Generate token** and copy it immediately (shown once only)
4. Store the token in your secret manager

Example call:

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/trig_XXX/fire \
  -H "Authorization: Bearer sk-ant-oat01-xxxxx" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "Optional freeform context passed to the routine"}'
```

Returns a session ID and URL. Open the URL to watch the run.

The `text` field is freeform - if you POST JSON, the routine receives it as a literal string and must parse it in the prompt.

**Important:** The `/fire` endpoint is under a dated beta header. Breaking changes ship behind new dated headers; the two most recent previous versions stay working to give callers time to migrate.

### GitHub triggers

Routines can subscribe to GitHub repository events. Each matching event starts a new session (no session reuse across events).

Required: the Claude GitHub App must be installed on the repo. Running `/web-setup` grants clone access but does NOT install the App - the trigger setup prompts you to install it when needed.

Supported event categories: pull request, PR review, PR review comment, push, release, issues, issue comment, sub-issues, commit comment, discussion, discussion comment, check run, check suite, merge queue entry, workflow run, workflow job, workflow dispatch, repository dispatch.

For PR events, you can filter by: author, title, body, base branch, head branch, labels, draft state, merged state, fork origin.

**Preview limit:** GitHub events have per-routine and per-account hourly caps. Events beyond the cap are silently dropped (not queued). Check current limits at claude.ai/code/routines.

See `references/triggers.md` for combining triggers and example filter setups.

## Cloud Environments

Each routine runs in a cloud environment. The environment controls three things:

- **Network access level**: None, Trusted (default, allowlists package registries + GitHub), Full, or Custom (your own allowlist)
- **Environment variables**: `.env` format, one `KEY=value` per line, no quotes around values
- **Setup script**: Bash script that runs as root on Ubuntu 24.04 before Claude Code launches

Environments are shared across routines. Create dedicated environments when a routine needs different credentials or network access than the default.

**No dedicated secrets store exists yet.** Env vars and setup scripts are visible to anyone who can edit the environment. Scope accordingly.

**Pre-installed tools:** Python, Node 20-22 via nvm, Ruby, PHP 8.4, Java 21, Go, Rust, C/C++, Docker, Postgres 16, Redis 7, git, jq, ripgrep, tmux. See `references/environments.md` for the full list and resource limits (4 vCPU, 16 GB RAM, 30 GB disk).

## Connectors

Routines can read from and write to external services via your MCP connectors (Slack, Linear, Google Drive, Gmail, etc.).

- All your connected connectors are included by default when creating a routine
- **Remove any the routine doesn't need** - this is a security best practice
- Add more from Settings > Connectors on claude.ai
- Everything the routine does through a connector appears as YOU (your Slack user, your Linear account, your GitHub identity)

## Repositories and Branch Permissions

- Each repo you select is cloned fresh from the default branch at the start of every run
- By default, Claude can only push to branches prefixed with `claude/`. This prevents accidental modifications to protected branches.
- To allow pushes to any branch, enable **Allow unrestricted branch pushes** per repository when creating or editing the routine
- Routines create `claude/`-prefixed branches automatically for their changes

Anything committed to the repo is available in the session. This includes `CLAUDE.md`, `.claude/settings.json`, `.claude/skills/`, `.claude/agents/`, `.claude/commands/`, and `.mcp.json`. User-level config (like `~/.claude/CLAUDE.md`) is NOT available - commit it to the repo or it won't run in the cloud.

## Usage and Daily Limits

Routines draw down the same subscription usage as interactive sessions. In addition, they have daily caps on how many runs can start per account:

| Plan | Routine runs per day |
|------|---------------------|
| Pro | 5 |
| Max | 15 |
| Team | 25 |
| Enterprise | 25 |

When the cap is hit, organizations with extra usage enabled can keep running on metered overage. Without extra usage, additional runs are rejected until the window resets.

Check current consumption at [claude.ai/code/routines](https://claude.ai/code/routines) or [claude.ai/settings/usage](https://claude.ai/settings/usage).

## Managing Runs

Each trigger firing creates a new session. From the routine's detail page:

- **Run now** - trigger immediately without waiting for the next scheduled run
- **Pause/resume** - keep the routine configured but stop it from running
- **Edit** - change prompt, repos, environment, connectors, or any trigger
- **Delete** - remove the routine; past sessions remain in your session list

Click any run to open it as a full session. From there you can review changes, create a PR, or continue the conversation manually.

## Safety Rules

These apply to every routine. Include the relevant ones in your prompt.

1. **Routines run as you.** Commits, Slack messages, Linear tickets all appear under your identity. Review output formats before enabling auto-reporting.
2. **No approval prompts during a run.** There is no "are you sure?" step. The prompt must be explicit about what not to do.
3. **Never commit secrets.** Don't include env var values in commit messages, GitHub issues, or Slack reports. Reference by name: `"$API_KEY was rejected"`, not `"sk-abc123 was rejected"`.
4. **Never modify database schemas or run migrations automatically.**
5. **Never push a fix that fails the build.**
6. **Err on the side of escalation.** If the prompt is unsure whether an action is safe, it should open a GitHub issue and stop.
7. **Keep connector scope tight.** Remove connectors the routine doesn't actually use.

## Starting Safely

For any routine that can take destructive actions (push code, send messages, open issues):

1. **First week: report-only mode.** Write the prompt so it only reports what it *would* do, without actually doing it. Watch the sessions. Verify the diagnosis quality.
2. **Second week: enable actions but keep branch restrictions.** Let it push to `claude/` branches. Review every commit. Don't remove branch restrictions yet.
3. **Third week+: gradual expansion.** Once you trust the routine, expand its scope if needed.

## Pitfalls

Read `references/pitfalls.md` before deploying a routine that takes real actions. The top ones:

- Identity leakage (routine acts as you)
- No approval prompts mid-run
- Daily run limits catch people off guard
- Connectors included by default = too much default access
- GitHub webhook events silently dropped past hourly caps
- Env var leakage through commit messages and issue bodies
- Cloud session can't see your local `~/.claude/` config
- Setup scripts don't run on resumed sessions, only new ones

## Reference Files

- `references/prompt-design.md` - what a well-written routine prompt looks like
- `references/triggers.md` - detailed schedule/API/GitHub trigger guidance
- `references/environments.md` - environments, setup scripts, network access, installed tools
- `references/github-setup.md` - GitHub App vs /web-setup, branch permissions
- `references/routine-vs-alternatives.md` - when to use a routine vs /loop vs Desktop scheduled task vs GitHub Actions
- `references/pitfalls.md` - full list of gotchas and how to avoid them

## Official Docs

- Routines overview: https://code.claude.com/docs/en/routines
- Cloud environment: https://code.claude.com/docs/en/claude-code-on-the-web
- Announcement: https://claude.com/blog/introducing-routines-in-claude-code
