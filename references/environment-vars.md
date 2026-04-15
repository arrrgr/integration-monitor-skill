# Environment Variables Reference

Configure these in a cloud environment at claude.ai before creating the routine.

## Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| HEALTH_ENDPOINT | The integration's health check URL | https://your-app.railway.app/health |
| SYNC_CHECK_ENDPOINT | Returns sync status, timestamps, record counts | https://your-app.railway.app/api/sync-status |
| SLACK_WEBHOOK_URL | Slack incoming webhook for the reporting channel | https://hooks.slack.com/services/xxx/xxx/xxx |

## Source System Credentials

Add the API key or token for the source system. Name it clearly:

| Variable | Example services |
|----------|-----------------|
| SMARTLEAD_API_KEY | Smartlead |
| HUBSPOT_API_KEY | HubSpot |
| STRIPE_SECRET_KEY | Stripe |

## Target System Credentials

Add credentials for the target system. These vary by service:

| Variable | Example services |
|----------|-----------------|
| SALESFORCE_ACCESS_TOKEN + SALESFORCE_INSTANCE_URL | Salesforce |
| ATTIO_API_KEY | Attio |
| AIRTABLE_API_KEY + AIRTABLE_BASE_ID | Airtable |

## Security Rules

- Each routine should use its own dedicated environment. Do not share environments across routines that monitor different integrations.
- Use the narrowest credentials possible. Read-only API keys are preferable for monitoring.
- Rotate credentials on a schedule. If a monitoring token expires, the routine will report all checks as failing (the self-check in the prompt template catches this).
- Never store credentials in SKILL.md, the monitoring prompt, or any committed file. They belong in the cloud environment only.
