# Routines vs Alternatives

Routines aren't always the right tool. This reference helps pick between routines, `/loop`, Desktop scheduled tasks, GitHub Actions, and autonomous AI agents.

## Quick Decision Table

| Use case | Best tool | Why |
|----------|-----------|-----|
| Nightly scheduled task that must run without your laptop open | Routine | Cloud-hosted, survives restarts |
| Quick repeating task inside an open CLI session | `/loop` | Lighter weight, no routine overhead |
| Task needing local file access (your Downloads folder, local scripts) | Desktop scheduled task | Runs on your machine |
| Deterministic script with no AI reasoning needed | GitHub Actions / cron | No need to pay for AI per run |
| Long-running stateful agent that maintains context across interactions | Full agent framework | Routines are short-lived, not stateful |
| React to a GitHub event with AI reasoning | Routine with GitHub trigger | Dynamic response, not fixed logic |
| Run the same prompt across many inputs in parallel | Agent framework or batch API | Routines are one-at-a-time per trigger |

## Routine vs `/loop`

`/loop` runs a prompt on a local schedule inside an open CLI session. Limitations:

- Requires your session to be open
- Stops when you close the terminal
- Bound to your local environment
- Counts against interactive usage

Use `/loop` for:
- Quick polling during active debugging ("check the build status every minute while I work on this")
- Experiments with a scheduled prompt before promoting it to a routine
- Anything you want to stop when you close your laptop

Use a routine for:
- Anything that must keep running regardless of your machine state
- Work that fires when you're asleep or on vacation
- Production workflows

## Routine vs Desktop Scheduled Task

Desktop scheduled tasks run locally on your Mac. Routines run on Anthropic's cloud.

Use a Desktop scheduled task for:
- Tasks needing access to local files (your Documents, Downloads, external drives)
- Tasks using local-only tools or credentials (AWS SSO sessions, local databases)
- Tasks where the data shouldn't leave your machine

Use a routine for:
- Everything else
- Anything that should survive a machine restart
- Anything you want to monitor from a phone

Note: the Desktop app's **Schedule** page shows both local tasks and routines in the same grid. When creating, choose **New local task** vs **New remote task** to pick.

## Routine vs GitHub Actions / Cron Jobs

Routines prompt an AI model on a schedule. GitHub Actions and cron run fixed scripts.

Use GitHub Actions / cron for:
- Deterministic work with no AI reasoning required (run tests, deploy code, send alert on threshold)
- Work where consistency matters more than adaptability
- Work where you want zero LLM cost per run
- Work that needs to run on every push/PR with minimal latency

Use a routine for:
- Work that benefits from understanding context (triage alerts by reading stack traces, groom issues by reading content)
- Work where the "right action" depends on what Claude finds
- Work too tedious to fully script but too structured to fully manual

Common pattern: GitHub Actions for deterministic CI, routines for judgment calls alongside.

## Routine vs Full Agent Framework

Routines are short-lived and stateless between runs. A full agent framework (LangChain, OpenAI Assistants, custom orchestration) maintains state across interactions.

Use a routine for:
- Unattended work with a clear single-task outcome per run
- Triggered work where each firing is independent
- Anything where "start fresh, do the thing, report, stop" fits

Use an agent framework for:
- Long-running work that maintains memory across many interactions
- Multi-step orchestration with branching that needs persistent state
- Anything with "conversation" semantics across hours or days

A routine IS an agent in the sense that it runs autonomously, uses tools, and makes decisions. It is NOT an agent in the sense of maintaining persistent state or running continuously.

## Routine vs Auto-Fix on Pull Requests

Claude Code's auto-fix feature responds to PR activity (CI failures, review comments) without a routine. Use it for:

- Fixing CI failures on your own PRs
- Responding to review comments
- Standard "make the build green" work tied to a specific PR

Use a GitHub-triggered routine for:
- Custom review logic (security checks, style checks, domain-specific rules)
- Actions beyond fixing (labeling, assigning, porting to other SDKs)
- Anything where you want fully custom behavior per event

They're complementary. Auto-fix handles the basics; a routine handles your custom workflow.

## When Not to Use ANY Automation

Some work is just better done by a human. Signs:

- The decision involves business judgment that's hard to encode
- The cost of a mistake is high and hard to roll back
- The task runs rarely enough that setup cost exceeds savings
- You don't actually trust the output without reviewing it anyway

If you'd review every output before acting on it, a routine isn't saving you time - it's just moving the work around. Either trust it to act autonomously (with safety rails) or don't automate it.
