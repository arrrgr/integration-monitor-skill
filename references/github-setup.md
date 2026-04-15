# GitHub Setup for Routines

Routines need GitHub access to clone repos, push branches, and react to events. Two ways to grant access.

## Two Auth Methods

| Method | How it works | Best for |
|--------|--------------|----------|
| **Claude GitHub App** | Install on specific repos during web onboarding at claude.ai/code. Access is scoped per-repo. | Teams that want explicit per-repo authorization. **Required for GitHub triggers.** |
| **`/web-setup`** | Run `/web-setup` in terminal to sync your local `gh` CLI token to your Claude account. Access matches whatever your `gh` token can see. | Individual developers who already use `gh`. |

Either method works for cloning and pushing. `/schedule` checks for either form of access and prompts you to run `/web-setup` if neither is configured.

## GitHub Triggers Require the App

Running `/web-setup` grants cloning access but does NOT install the Claude GitHub App and does NOT enable webhook delivery. GitHub event triggers specifically require the App.

If you start with `/web-setup` and later want GitHub triggers, install the App on those repos. The trigger setup flow prompts you if the App is missing.

Auto-fix for pull requests also requires the App.

## Branch Permissions

By default, routines can only push to branches prefixed with `claude/`. This is a safety feature - it prevents routines from accidentally modifying protected or long-lived branches like `main` or `production`.

Effects:

- Routines create `claude/`-prefixed branches automatically for their changes
- Commits land on `claude/` branches, not on `main`
- A human typically needs to open or merge the PR

### When to enable unrestricted branch pushes

Per-repository toggle: **Allow unrestricted branch pushes**.

Enable it only when:

- The repo has robust CI that catches bad code before deploy
- Protected branches with required reviews are configured server-side
- You understand the routine well enough to trust it to pick branches itself
- The routine's prompt is explicit about which branches it's allowed to touch

For any routine that might push during the research preview, keep the default restriction and let a human merge. The friction of approving a `claude/fix-xyz` PR is small compared to the cost of a routine pushing broken code to main.

## The GitHub Proxy

All git operations (clone, fetch, push) go through a dedicated proxy inside the cloud sandbox. Effects:

- Your GitHub token never enters the container. The git client uses a scoped credential that the proxy verifies and translates.
- `git push` is restricted to the current working branch
- Standard operations work normally - you don't interact with the proxy directly

## The Claude GitHub App Permissions

When installing the App on a repo, it gets these permissions. Review what you're granting:

- Read/write access to code (for cloning and pushing)
- Read/write access to pull requests (for opening/commenting)
- Read/write access to issues (for opening/commenting)
- Read access to metadata
- Receives webhooks for subscribed events

Scope the installation to specific repos rather than granting org-wide access.

## Disabling `/web-setup`

Team and Enterprise admins can disable `/web-setup` from:

```
claude.ai/admin-settings/claude-code
```

Toggle: "Quick web setup". When disabled, users must use the GitHub App route.

Organizations with Zero Data Retention (ZDR) enabled cannot use `/web-setup` or other cloud session features.

## Common Setup Issues

**"I ran /web-setup but GitHub triggers aren't firing"**: `/web-setup` doesn't install the App. Install it explicitly on the repo you want triggers for.

**"The routine can't push to my main branch"**: default branch permission restriction. Either use `claude/` branches and merge via PR, or enable "Allow unrestricted branch pushes" per-repo.

**"My personal repo isn't showing up in the routine creation flow"**: the App wasn't installed on it. Go to github.com/settings/installations, find the Claude GitHub App, and add the repo to the installation.

**"Token from /web-setup stopped working"**: it expires with your `gh` auth. Re-run `/web-setup` to refresh, or switch to the App for longer-lived access.
