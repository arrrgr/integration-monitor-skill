---
name: integration-monitor
description: "Build a self-healing integration monitoring routine for Claude Code Routines. Use this skill whenever the user wants to set up automated monitoring for an API integration, CRM sync, webhook pipeline, or data flow between services. Also use when the user mentions self-healing integrations, integration health checks, automated monitoring agents, or wants to create a Claude Code Routine that watches an integration and fixes issues autonomously. Covers prompt generation, environment setup, trigger configuration, Slack reporting, and auto-fix safety rules."
---

# Integration Monitor Routine Skill

Build autonomous monitoring routines that detect, diagnose, and fix integration failures using Claude Code Routines.

## What This Skill Does

Generates a complete, production-ready Claude Code Routine configuration for monitoring any integration between two services. The output includes a self-contained monitoring prompt, environment variable list, trigger recommendation, and safety rules.

## When to Use

- Setting up monitoring for a CRM sync (e.g., Smartlead to Salesforce, HubSpot to Attio)
- Watching a webhook pipeline between services
- Monitoring any data flow that depends on external APIs you don't control
- Building a Routine that auto-fixes common integration failures

## Prerequisites

- Claude Code on the web enabled (Pro, Max, Team, or Enterprise plan)
- GitHub repo containing the integration code, connected to Claude Code
- A cloud environment configured with the relevant API credentials
- Slack connector or webhook URL for reporting

## Step 1: Gather Integration Details

Before generating the routine, collect these from the user:

1. **Source system** (e.g., Smartlead, HubSpot, Stripe)
2. **Target system** (e.g., Salesforce, Attio, your database)
3. **Client or project name** (used to label Slack reports)
4. **Health endpoint URL** (the integration's /health or status endpoint)
5. **Sync check endpoint** (returns last sync timestamp, record counts)
6. **Expected sync interval** (how often the integration runs - every 15 min, hourly, etc.)
7. **Lightweight auth-check API calls** for each service (a GET that verifies credentials are valid)
8. **Reporting channel** (Slack channel name or webhook URL)
9. **Risk tolerance** for auto-fixes (conservative = escalate everything, moderate = fix config issues, aggressive = fix code issues too)

## Step 2: Generate the Monitoring Prompt

Use the template in `references/prompt-template.md`. Replace all `[PLACEHOLDER]` values with the details gathered in Step 1.

Key customization points:

- **Phase 1 health checks**: Add or remove checks based on what the integration touches. If there's a database, add a DB connectivity check. If there are multiple target systems, add auth checks for each.
- **Phase 3 auto-fix rules**: Adjust based on risk tolerance. Conservative mode should comment out Option A entirely and always escalate. Moderate mode uses Option A as written. Aggressive mode can expand Option A to include simple code fixes beyond config changes.
- **Phase 4 reporting format**: Adapt the Slack message structure to match what the user's team expects. Some teams want emoji status indicators, some want links to dashboards, some want @mentions on failures.
- **Flap detection**: The template escalates after 2 auto-fix attempts for the same issue. Adjust this threshold based on how noisy the integration is.

## Step 3: Configure the Routine

Guide the user through creating the routine at claude.ai/code/routines:

1. **Name**: Use the pattern "Monitor: [Client] - [Source]-[Target] Sync"
2. **Prompt**: Paste the generated prompt from Step 2
3. **Repository**: Select the GitHub repo containing the integration code
4. **Environment**: Create or select a cloud environment with the required env vars (see `references/environment-vars.md`)
5. **Trigger**: Recommend a schedule trigger. Default to every 6 hours (`0 */6 * * *`) unless the user has a reason to go more or less frequent. See `references/trigger-guidance.md` for the tradeoffs.
6. **Connectors**: Include Slack. Remove everything else unless the routine needs it.
7. **Branch permissions**: Keep the default (claude/ prefix only) unless the user explicitly wants unrestricted pushes.

Alternatively, from the CLI: `/schedule [routine description] every 6 hours`

Note: `/schedule` creates schedule triggers only. API and GitHub triggers must be added via the web UI.

## Step 4: Validate and Test

After creating the routine:

1. Click "Run now" on the routine's detail page to trigger an immediate test run
2. Watch the session at claude.ai/code to see what the agent does
3. Verify the Slack report arrives and is formatted correctly
4. If the integration is healthy, confirm all checks pass
5. If possible, intentionally break something minor (e.g., revoke a test token) and run again to verify detection and reporting work

Recommend running in **report-only mode** for the first week. Comment out Phase 3 Option A (auto-fix) in the prompt. Once the user trusts the diagnosis quality, re-enable auto-fixes.

## Critical Safety Rules

These MUST be included in every generated prompt:

- NEVER skip health checks. Run all of them every time.
- NEVER push a fix that fails the build step.
- NEVER modify database schemas or run migrations automatically.
- NEVER commit secrets, tokens, or credentials to the repo.
- NEVER include env var values in GitHub issues, commit messages, or Slack reports. Reference by name only (e.g., "$SMARTLEAD_API_KEY was rejected").
- If unsure whether a fix is safe: escalate. Always err on the side of caution.
- After 2 auto-fix attempts for the same issue, escalate instead of fixing again.

## Pitfalls to Warn Users About

See `references/pitfalls.md` for the full list. Always mention these to the user:

1. **Routines run as you** - commits, Slack messages, and GitHub issues carry the user's identity
2. **No approval prompts** - the routine has full autonomous access to included repos and connectors
3. **Daily run limits** - Pro: 5/day, Max: 15/day, Team/Enterprise: 25/day
4. **Monitor self-check** - if the monitor's own credentials expire, every check fails and it misdiagnoses the integration as broken
5. **Rate limit compounding** - monitoring API calls eat into shared rate limits
6. **Slack noise** - 4 healthy-status messages per day per integration adds up fast
