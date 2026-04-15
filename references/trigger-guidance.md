# Trigger Guidance

## Schedule Triggers (Recommended Default)

| Frequency | Cron | Runs/day | Best for |
|-----------|------|----------|----------|
| Every hour | 0 * * * * | 24 | Mission-critical integrations, real-time syncs |
| Every 6 hours | 0 */6 * * * | 4 | Most integrations (recommended default) |
| Every 12 hours | 0 */12 * * * | 2 | Low-priority or stable integrations |
| Daily | 0 9 * * * | 1 | Batch syncs that run once per day |
| Weekdays only | 0 9 * * 1-5 | 1 (weekdays) | Business-hours-only integrations |

### Choosing a frequency

**Every 6 hours is the sweet spot for most integrations.** Here's why:

- **Every hour** burns through daily run limits fast (Pro plan only allows 5 runs/day total across all routines). Only use this if the integration is revenue-critical and failures cost real money per hour.
- **Every 6 hours** gives you 4 checks/day. Enough to catch issues before a client notices on the same business day. Leaves headroom in your daily run limit for other routines.
- **Every 12 hours** is fine for integrations where a half-day delay in detection is acceptable.
- **Daily** is only appropriate for batch jobs that run once per day anyway.

### Daily run limits by plan

| Plan | Runs/day | At 6h frequency, max routines |
|------|----------|-------------------------------|
| Pro | 5 | 1 routine |
| Max | 15 | 3 routines |
| Team | 25 | 6 routines |
| Enterprise | 25 | 6 routines |

Extra runs beyond these caps require extra usage enabled (metered overage).

### Timing notes

- Times are entered in your local timezone and converted automatically.
- Runs may start a few minutes after the scheduled time due to stagger. The offset is consistent per routine.
- Custom cron expressions (e.g., every 2 hours, first of each month) can be set via `/schedule update` in the CLI. Minimum interval is 1 hour.

## API Triggers (Advanced)

Use API triggers to wire the monitor into your deploy pipeline or alerting system:

- **Post-deploy verification**: Your CD pipeline calls the routine after each deploy to run smoke checks.
- **Alert-triggered diagnosis**: Your uptime monitor (e.g., Better Uptime, PagerDuty) hits the routine's API endpoint when it detects a failure, so the routine diagnoses the root cause immediately rather than waiting for the next scheduled run.

API triggers are configured from the web UI only. Each routine gets its own endpoint and bearer token. The token is shown once on generation - store it securely.

## GitHub Triggers (Advanced)

Use GitHub triggers to run the monitor in response to code changes:

- **Post-push check**: Run the monitor after every push to main to verify the integration still works after a deploy.
- **PR review**: Run a lighter version of the health checks on PR open to catch integration-breaking changes before merge.

GitHub triggers require the Claude GitHub App installed on the repo. Events beyond the hourly cap are silently dropped during the research preview.

## Combining Triggers

A single routine can have multiple triggers. A good combination for critical integrations:

1. **Schedule**: Every 6 hours for regular monitoring
2. **API**: Called by your deploy pipeline after each production deploy
3. **GitHub**: On push to main, run a quick health check

All three use the same prompt. The routine adapts to what it finds each time.
