# Prompt Design for Routines

Routines run autonomously with no human in the loop during execution. The prompt is the entire brain of the routine. If the prompt is ambiguous, the routine will improvise - sometimes productively, sometimes destructively.

## The Core Principle: Self-Contained

A routine prompt must be fully self-contained. The session starts fresh every run with no memory of previous runs (beyond what's committed to the repo or external state).

Do NOT write prompts that assume:
- Context from previous runs ("as before, check the same endpoints")
- Knowledge of recent conversations with you ("you know what I mean by the sync issue")
- Access to files on your local machine
- Access to user-level Claude Code configuration (`~/.claude/CLAUDE.md`, personal MCP configs)

DO write prompts that:
- Spell out every step
- Define success and failure explicitly
- Include all URLs, identifiers, and thresholds the routine needs
- Reference env vars by name (e.g., `$API_KEY`) - the value is injected at runtime

## Structure: The 4-Phase Pattern

Most operational routines (monitoring, triage, review) fit a 4-phase structure:

1. **Gather** - check state, read inputs, fetch data
2. **Diagnose** - analyze what you found
3. **Act** - take action OR escalate
4. **Report** - tell someone what happened

Why this works:

- **Separation of concerns** makes the prompt easier to debug when it misbehaves
- **Explicit escalation** prevents the routine from taking action when it's uncertain
- **Reporting as a required phase** means you always know what happened, even on "nothing to do" runs

For creative or generative routines (drafting docs, porting code, writing content), the structure is different - typically Read → Generate → Validate → Open PR.

## Decision Gates

Every "should I take action X?" moment needs an explicit gate. Bad prompt:

> If the tests fail, fix them.

What counts as "fix"? Change the test? Change the code? Change both? What if the fix touches unrelated files?

Good prompt:

> If the tests fail:
> 1. Read the test file and the file under test
> 2. If the failure is a missing import or typo, fix it in a claude/fix-tests branch and open a PR
> 3. If the failure indicates a logic change, open a GitHub issue describing what's wrong and stop
> 4. If you're unsure whether the fix is safe, open a GitHub issue and stop

The routine needs the decision tree spelled out.

## What to Explicitly Forbid

Every prompt should include explicit "never do this" rules. Routines don't have approval prompts to catch mistakes.

Common forbids:

- Never force-push
- Never push to main/master/production branches
- Never run database migrations
- Never modify files outside [specific paths]
- Never commit files matching [patterns - .env, *.pem, credentials.json]
- Never include environment variable VALUES in any output (commits, issues, Slack messages) - reference by name only
- Never take actions on behalf of users other than [authorized list]
- Never send messages to channels other than [allowlist]

## Output Formats

Specify exact output formats for anything the routine sends externally. Don't let it improvise Slack message structure - it will drift run-to-run and your team will have trouble scanning the channel.

Bad:

> Post a summary to Slack when done.

Good:

> Post to $SLACK_WEBHOOK_URL with this exact structure:
> ```json
> {"text": "*[Project] Nightly Review*\nStatus: [healthy | fixed | escalated]\nTime: [UTC timestamp]\nSummary: [one-line]\nDetails: [link to session or issue]"}
> ```

## Test the Prompt Before Enabling

Before a routine is live:

1. **Run it manually from the session** you drafted it in. Paste the prompt into a regular Claude Code session with the same repo and connectors. See what Claude does.
2. **Create the routine, then hit "Run now"** before the first scheduled fire. Watch the session happen.
3. **For destructive routines:** run in report-only mode first. Have the prompt describe what it *would* do without actually doing it. Run for a week. Then enable actions.

## Prompt Length

Routine prompts aren't charged like tokens in a conversation - each run starts fresh. Don't artificially compress the prompt. A 2,000-word prompt that specifies exactly what to do is better than a 300-word prompt that leaves the routine to interpret.

However, keep prompts focused on this specific routine. Generic best-practices ("write clean code", "follow SOLID principles") waste attention. Be specific to the task.

## Example: Well-Structured Monitoring Prompt

```
# Nightly DB Backup Verification

You verify that last night's database backup completed successfully and the
backup file is valid.

## Environment
- BACKUP_CHECK_URL: endpoint that returns last backup metadata
- BACKUP_S3_BUCKET: where backups are stored
- SLACK_WEBHOOK_URL: reporting channel

## Phase 1: Check
1. GET $BACKUP_CHECK_URL. Expected: response with "last_backup_at" timestamp
   within the last 24 hours and "status": "completed".
2. If the timestamp is older than 24 hours OR status is not "completed":
   record as FAILED.
3. List objects in $BACKUP_S3_BUCKET from the last 24 hours. Expected: at
   least one object > 100 MB.
4. If no object found or size < 100 MB: record as FAILED.

## Phase 2: Report
If all checks pass, POST to $SLACK_WEBHOOK_URL:
{"text": "*DB Backup Verification*\nStatus: OK\nLast backup: [timestamp]\nSize: [size]"}

If any check failed, POST:
{"text": "*DB Backup Verification*\nStatus: FAILED\nFailed check: [which]\nDetails: [what was wrong]\nAction needed: verify backup system immediately"}

## Rules
- Do NOT attempt to run a backup yourself
- Do NOT modify any database
- Do NOT access backup file contents - only check metadata and size
- If you cannot reach $BACKUP_CHECK_URL, report as FAILED with that detail
```

Notice: no ambiguity about what to check, what counts as failure, what to say, or what NOT to do.
