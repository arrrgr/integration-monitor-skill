# Triggers

Routines start when one of their triggers fires. A single routine can combine multiple triggers - the same prompt runs in all cases.

## Schedule Triggers

Run the routine on a recurring cadence.

### Presets

Available in the web UI:

| Preset | Meaning |
|--------|---------|
| Hourly | Every hour |
| Daily | Once per day at chosen time |
| Weekdays | Once per weekday at chosen time |
| Weekly | Once per week on chosen day/time |

### Custom cron

For custom intervals (every 2 hours, every 6 hours, first of each month, etc.):

1. Create the routine with any preset
2. Run `/schedule update` in the CLI
3. Set the specific cron expression

Constraints:

- Minimum interval: **1 hour**. Expressions more frequent are rejected.
- Times are entered in local timezone and converted automatically
- Runs may start a few minutes late due to stagger (consistent offset per routine)

### Frequency Guidance

Match frequency to the nature of the work AND your daily run limit:

| Frequency | Daily runs | Pro (5/day) | Max (15/day) | Team (25/day) |
|-----------|-----------|-------------|--------------|---------------|
| Hourly | 24 | Exceeds cap | Exceeds cap | Exceeds cap |
| Every 2h | 12 | Exceeds cap | 1 routine | 2 routines |
| Every 4h | 6 | Exceeds cap | 2 routines | 4 routines |
| Every 6h | 4 | 1 routine | 3 routines | 6 routines |
| Every 12h | 2 | 2 routines | 7 routines | 12 routines |
| Daily | 1 | 5 routines | 15 routines | 25 routines |

For monitoring or triage work, every 6 hours is a good default. Hourly drains your cap and adds noise. Daily misses same-business-day detection.

## API Triggers

Each routine gets a dedicated `/fire` endpoint and bearer token. POST to it to trigger a run on demand.

### When to use API triggers

- **Alert-to-action**: your monitoring tool calls the routine when an error threshold is crossed
- **Deploy verification**: your CD pipeline calls the routine after each deploy
- **Internal tools**: any button, form, or script can trigger a routine
- **Chat-ops**: route Slack slash commands or similar through the API

### Setup

API triggers are configured from the web UI only. The CLI cannot create or revoke tokens.

1. Edit the routine at claude.ai/code/routines
2. Scroll to **Select a trigger**, click **Add another trigger**, choose **API**
3. Copy the URL from the modal
4. Click **Generate token** and copy the token immediately. **It's shown once only.** Store it in your secret manager.
5. Call the endpoint

### Example

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/trig_01ABCDEFGHJKLMNOPQRSTUVW/fire \
  -H "Authorization: Bearer sk-ant-oat01-xxxxx" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sentry alert SEN-4521 fired in prod. Stack trace attached."}'
```

Response:

```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01HJKLMNOPQRSTUVWXYZ",
  "claude_code_session_url": "https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ"
}
```

Open the session URL to watch the run in real time.

### The `text` field

The body accepts an optional `text` field. This is passed to the routine as freeform context alongside the saved prompt.

**It is NOT parsed.** If you send structured JSON inside `text`, the routine receives it as a literal string. Your prompt must handle parsing:

```
A JSON payload may be passed in the text field. Parse it and extract:
- alert_id
- service
- stack_trace

If the text is not valid JSON, treat it as a free-form alert description.
```

### Token rotation

To rotate or revoke a token, go back to the same API trigger modal and click **Regenerate** or **Revoke**. The routine can keep running; only the token changes.

### Beta header

The `/fire` endpoint uses a dated beta header: `experimental-cc-routine-2026-04-01`. During research preview:

- Request and response shapes may change
- Rate limits may change
- Breaking changes ship behind new dated headers
- The two most recent previous header versions continue working to give callers time to migrate

Plan for migration when wiring API triggers into production systems.

## GitHub Triggers

Run the routine automatically when matching events occur on a connected repository.

### Supported events

| Category | When it fires |
|----------|---------------|
| Pull request | PR opened, closed, assigned, labeled, synchronized, etc. |
| PR review | Review submitted, edited, dismissed |
| PR review comment | Comment on a PR diff created, edited, deleted |
| Push | Commits pushed to a branch |
| Release | Release created, published, edited, deleted |
| Issues | Issue opened, edited, closed, labeled, etc. |
| Issue comment | Comment on issue or PR created, edited, deleted |
| Sub issues | Sub-issue added or removed |
| Commit comment | Commit or diff commented on |
| Discussion | Discussion created, edited, answered |
| Discussion comment | Discussion comment created, edited, deleted |
| Check run | Check run created, requested, completed |
| Check suite | Check suite completed or requested |
| Merge queue entry | PR enters or leaves merge queue |
| Workflow run | GitHub Actions run starts or completes |
| Workflow job | Job queued or completes |
| Workflow dispatch | Workflow manually triggered |
| Repository dispatch | Custom `repository_dispatch` event |

### PR filters

Narrow which PRs trigger the routine. ALL filter conditions must match.

| Filter | Matches |
|--------|---------|
| Author | PR author's GitHub username |
| Title | Text in PR title |
| Body | Text in PR description |
| Base branch | Branch the PR targets |
| Head branch | Branch the PR comes from |
| Labels | Labels applied to the PR |
| Is draft | Draft state |
| Is merged | Merged state |
| From fork | Fork origin |

### Useful filter combinations

- **Auth module review**: base branch `main`, head branch contains `auth-provider`
- **External contributor triage**: from fork is `true`
- **Ready-for-review only**: is draft is `false`
- **Label-gated backport**: labels include `needs-backport`
- **Production deploys only**: base branch `main` AND labels include `deploy`

### Setup

GitHub triggers are configured from the web UI only.

1. The **Claude GitHub App** must be installed on the repo. `/web-setup` alone is NOT enough - the App is required for webhook delivery. The trigger setup prompts you to install it if missing.
2. Edit the routine, add a GitHub event trigger
3. Select repo, event, and filters

### Session-per-event

Each matching event creates its own session. Two pushes = two sessions. No state shared between them.

### Hourly caps (research preview)

GitHub events have per-routine and per-account hourly caps. Events beyond the cap are **silently dropped, not queued**. Check current limits at claude.ai/code/routines.

If your use case requires guaranteed delivery for every event, don't rely solely on GitHub triggers during preview. Combine with a schedule trigger that catches up on anything missed.

## Combining Triggers

A single routine can have multiple triggers. The prompt runs in all cases - design the prompt to handle any entry point.

### Example: Deploy verification routine

- **API trigger**: your CD pipeline calls it after each deploy
- **Schedule trigger**: runs hourly as a belt-and-suspenders check
- **GitHub trigger**: on release published, runs to verify

The prompt checks the same things regardless of what triggered the run. The reporting adapts based on context available:

```
Determine your trigger context:
- If the text field contains a deploy ID, this is a post-deploy check
- If it's a scheduled run, this is a routine hourly check
- If a release event, this is a post-release verification

Run the same health checks in all cases. Adjust the report headline
accordingly.
```

## Pausing and Disabling

Toggle a routine off from its detail page without losing its configuration. Paused routines don't run until you re-enable them. Use this when:

- You're changing a downstream system and don't want the routine firing during migration
- You want to temporarily silence a noisy routine while investigating
- You're debugging and don't want scheduled runs interfering
