# Pitfalls and Edge Cases

Things that will bite you if you don't think about them upfront.

## Identity and Permissions

**Routines run as you.** Commits carry your GitHub username. Slack messages come from your linked account. GitHub issues are opened under your name. If the routine posts a badly worded triage message to a client-facing Slack channel or opens a confusing GitHub issue at 3am, that's your name on it. Review your prompt's output formats carefully before enabling auto-reporting, and keep client-facing channels separate from your internal monitoring channel.

**There are no approval prompts during a run.** The routine has full autonomous access to whatever repos and connectors you give it. No "are you sure?" step. A poorly written prompt can push broken code, open dozens of duplicate issues, or spam a Slack channel. This is why starting in report-only mode matters.

**Branch permissions default to claude/ prefix only.** This is a safety feature. If your deploy pipeline auto-deploys from main, keep this restriction. Have a human merge the fix branch after reviewing it.

## Monitoring the Monitor

**Your monitor can break too.** Health checks that require auth can create a false positive loop. If the monitoring routine's own API token expires, every check fails and it diagnoses the integration as broken when actually the monitor itself is the problem. The prompt template includes a "Check 0: Self-check" step that catches this. Always include it.

**Stale code diagnosis.** The routine clones the repo fresh from the default branch every run. If someone is mid-deploy, or there's a known-broken commit on main that's already being fixed, the routine will diagnose against that broken code and might open a confusing GitHub issue about something already in progress. The prompt template includes a check for recent commits before escalating.

## Resource Contention

**Rate limit compounding.** Your routine makes API calls to the source and target systems to verify health. If the integration itself is also making calls on the same credentials, your monitoring runs eat into shared rate limits. At 4 runs/day this is usually fine, but if you add more frequent checks or your integration is already near its rate ceiling, the monitor can actually cause the failures it's trying to detect. Use read-only, lightweight API calls for health checks. Avoid endpoints that count against write limits.

**Daily run limits.** Pro: 5/day, Max: 15/day, Team/Enterprise: 25/day. Two integrations at 4 runs/day each = 8 runs, which exceeds the Pro limit. Plan your monitoring frequency against your plan's cap.

## Noise and Alert Fatigue

**Slack channel noise.** At 4 runs/day across 2 integrations, that's 8 "all clear" messages daily. Within a week your team will mute the channel, which defeats the purpose. Options:
- Only report failures (modify the Phase 4 reporting in the prompt to skip healthy reports)
- Post a single daily digest for healthy runs and individual messages for failures
- Use a dedicated low-priority channel for healthy reports and a high-priority channel for failures

**Flapping.** If the agent detects an issue, auto-fixes it, and the same issue comes back next run, that's a sign the root cause is deeper. The prompt template escalates after 2 auto-fix attempts for the same issue. If you're seeing repeat failures, make sure this logic is in your prompt.

## Security

**Environment variable leakage through commits.** The prompt says "never commit secrets," but the risk is more subtle. If the routine reads an env var and includes its value in a GitHub issue body, a commit message, or a Slack report, you've effectively leaked it. The prompt template explicitly instructs the agent to reference env vars by name ("$SMARTLEAD_API_KEY was rejected") rather than by value. Don't remove this instruction.

**Connector scope.** When creating a routine, all your connected MCP connectors are included by default. Remove any the routine doesn't need. A monitoring routine for your Smartlead-Salesforce sync doesn't need access to your Google Drive or Linear.

## Platform Considerations (Research Preview)

**GitHub webhook events can be silently dropped.** During the research preview, GitHub triggers have per-routine and per-account hourly caps. Events beyond the limit are dropped, not queued. If you're using GitHub triggers for anything critical, you might miss events and not know it.

**The API surface may change.** The /fire API endpoint ships under a beta header (experimental-cc-routine-2026-04-01). If you're wiring routines into production alerting via the API trigger, expect to update your integration when the API surface shifts. Anthropic keeps the two most recent header versions working to give callers time to migrate, but plan for it.

**Scheduled runs may start a few minutes late.** The offset is consistent per routine, so your 6am check might always fire at 6:04am. Don't set alerting thresholds so tight that normal stagger causes false positives.
