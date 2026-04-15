# Pitfalls and Edge Cases

Things that will bite you. Read before shipping a routine that takes real actions.

## Identity and Authority

### Routines run as you

Commits carry your GitHub username. Slack messages come from your linked account. GitHub issues open under your name. Linear tickets, Google Drive edits, Gmail sends - all attributed to you.

If a routine posts a badly worded message to a client channel or opens a confusing issue at 3am, that's your name on it. Collaborators won't know it was automated unless you label it.

**Mitigations:**
- Prefix automated outputs so readers know they're automated: `[AUTO]` in issue titles, `*Bot*` header in Slack messages
- Keep client-facing and internal channels separate
- Review a routine's outputs from a first run before letting it fire unattended

### No approval prompts during a run

The routine has full autonomous access to everything you gave it. No "are you sure?" step between decision and action. A bad prompt can push broken code, open dozens of duplicate issues, spam channels, or drain your daily run limit in minutes.

**Mitigations:**
- First week in report-only mode
- Tight branch restrictions (default `claude/` prefix)
- Explicit "never do X" rules in the prompt
- Start the routine paused; manually test before enabling

### Connectors default to "all included"

When creating a routine, ALL your connected MCP connectors are included by default. A monitoring routine accidentally has access to your Google Drive, Gmail, Linear, Slack - everything you have connected.

**Mitigations:**
- Remove connectors the routine doesn't need during creation
- Audit existing routines periodically and prune

## Usage and Limits

### Daily run limits catch people off guard

Pro: 5/day. Max: 15/day. Team/Enterprise: 25/day. These are TOTAL across all your routines, not per-routine.

Running two integrations at 4 checks/day each = 8 runs, which exceeds the Pro limit. Once you hit the cap, additional runs are rejected until the window resets (or you enable metered extra usage).

**Mitigations:**
- Calculate before enabling: sum of (runs per day) across all routines vs your plan cap
- Use schedule frequency deliberately; don't reach for hourly when daily would do
- Route urgent work through API triggers instead of more frequent scheduling

### Runs consume interactive usage too

Routines draw down the same usage limits as your interactive Claude Code sessions. A 10-minute routine run consumes usage like a 10-minute interactive session would.

If your daily interactive usage is already high, adding routines will push you closer to your plan limits faster.

### Scheduled runs start a few minutes late

The offset is consistent per routine - your 6am check may always fire at 6:04am. Don't set alerting thresholds so tight that normal stagger causes false positives.

## Cloud Environment Gotchas

### Your local config doesn't carry over

Routines run in a fresh cloud VM. User-level config at `~/.claude/` is NOT available. Plugins enabled only in user settings are NOT available. MCP servers added with `claude mcp add` (user scope) are NOT available.

If your prompt depends on behavior from a user-level `CLAUDE.md`, enabled plugins, or personal MCP servers - those aren't there in the cloud.

**Mitigations:**
- Commit everything needed to the repo's `.claude/` and `.mcp.json`
- Test routines against the repo clone, not against your local setup
- Use SessionStart hooks in the repo for cross-environment setup

### No dedicated secrets store

Env vars and setup scripts are visible to anyone who can edit the environment. There's no encryption-at-rest secrets vault tied to routines.

**Mitigations:**
- Use short-lived tokens where possible
- Rotate credentials periodically
- Assume env vars are "low-grade sensitive" rather than "high-grade secret"
- For high-sensitivity, consider having the routine fetch credentials from your secrets manager at runtime (if network access allows) rather than storing them in the environment

### Env var leakage through outputs

Your routine reads `$API_KEY` at runtime. If it includes the VALUE of that variable in a GitHub issue body, commit message, or Slack report, you've leaked it. The "never commit secrets" rule is necessary but not sufficient.

**Mitigations:**
- Explicitly instruct the prompt: "Reference env vars by NAME only, never include values"
- Audit a routine's first few outputs manually
- Rotate credentials if you suspect leakage

### Setup scripts don't run on resume

Setup scripts execute only at new session creation, not on resume. For routines this is usually fine (each trigger firing creates a new session) but worth knowing.

SessionStart hooks DO run on resume. If you need consistent setup on every start including resumes, use a SessionStart hook in the repo instead of a setup script.

## Triggers and Events

### GitHub webhook events are silently dropped past the cap

GitHub triggers have per-routine and per-account hourly caps during research preview. Events beyond the cap are dropped, not queued.

For anything critical (reacting to every PR, every push), this is a risk. You won't be notified that events were dropped.

**Mitigations:**
- Combine GitHub triggers with a schedule trigger that catches up on missed events
- Don't rely solely on GitHub triggers for guaranteed-delivery workflows
- Check current limits at claude.ai/code/routines

### API tokens shown once

When you generate an API trigger token, it's shown once. If you close the modal without copying it, you must regenerate - which invalidates the old token.

**Mitigations:**
- Copy immediately on generation
- Store in your secrets manager before closing the modal
- If lost, rotate by regenerating

### The /fire API is in beta

The endpoint uses a dated beta header (`experimental-cc-routine-2026-04-01`). Request/response shapes, rate limits, and token semantics may change during research preview.

Anthropic keeps the two most recent previous header versions working to give callers time to migrate. Plan for periodic updates to any production integration using the API trigger.

## Diagnostic Gotchas

### Monitor can misdiagnose when its own creds expire

If a routine's API credentials expire, every check fails. A naive prompt interprets this as "the integration is broken" and opens a bogus issue or pushes a "fix" for a problem that doesn't exist.

**Mitigations:**
- Include a self-check at the start of the prompt: "Before diagnosing, verify your own credentials work. If ALL auth checks fail, report credential expiration and stop."
- Treat universal failure as a red flag (the world usually doesn't break all at once)

### Stale code diagnosis

The routine clones the repo fresh from the default branch every run. If someone is mid-deploy or there's a known-broken commit on main that's already being fixed, the routine diagnoses against broken code.

**Mitigations:**
- Have the prompt check for recent commits (last 30 min) and open PRs targeting main before escalating
- Delay destructive actions when recent activity is detected
- Consider running against a stable release tag for production checks, not just default branch

### Rate limit compounding

Your routine makes API calls to the services you monitor. If the integration itself is also calling those APIs on the same credentials, your monitoring runs eat into shared rate limits.

At low frequencies this is invisible. At higher frequencies the monitor can cause the failures it's trying to detect.

**Mitigations:**
- Use read-only, lightweight API calls for health checks
- Avoid endpoints that count against write limits
- Use separate API credentials for the routine if the service supports it

## Noise Management

### Slack channel noise

At 4 runs/day across 2 routines with "report every run" prompts, that's 8 "all clear" messages daily. Within a week your team mutes the channel - defeating the purpose.

**Mitigations:**
- Report failures only; skip healthy runs
- Batch healthy runs into a single daily digest
- Split channels: high-signal for failures, low-priority for routine reports

### Flapping routines

Routine detects issue → auto-fixes → issue comes back next run → auto-fixes again → repeat. Each fix looks like progress; actually the root cause is deeper and you're not addressing it.

**Mitigations:**
- After N auto-fix attempts for the same issue (use 2), escalate instead
- Track recent fixes by scanning commit history at the start of each run
- Alert loudly on flapping patterns

## Platform Considerations (Research Preview)

### Everything is subject to change

Routines launched in research preview. Behavior, limits, UI, API surface - all can change.

**Mitigations:**
- Check the official docs periodically: https://code.claude.com/docs/en/routines
- Don't build mission-critical production automation on the API trigger yet (or do so with the expectation of maintenance burden)
- Have a fallback plan for anything you automate

### ZDR incompatibility

Organizations with Zero Data Retention enabled cannot use `/web-setup` or other cloud session features. This blocks routines entirely for ZDR orgs.

## Operational Discipline

### Document routines somewhere

Over time you'll accumulate routines. It gets hard to remember what each one does, why it was set up, what it's allowed to do.

**Mitigations:**
- Maintain a runbook in your team wiki: routine name, purpose, owner, schedule, what can trigger it, how to disable
- Include the routine prompt in a file in the repo so it's version-controlled
- Review the list quarterly and prune unused ones

### Have an off switch

If a routine misbehaves and you need to stop it immediately:

- Pause from the routine's detail page (fastest)
- Revoke API tokens if someone else can trigger it
- Remove connector access if it's doing damage through a specific service
- Delete the routine if you want to be thorough (past sessions remain)

Know where the off switch is BEFORE you need it.
