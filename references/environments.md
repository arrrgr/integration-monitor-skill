# Cloud Environments

Each routine runs in a cloud environment (shared with all Claude Code web sessions). The environment controls network access, env vars, and the setup script.

## What Carries Over from Your Machine

Cloud sessions start from a **fresh clone** of your repo. Anything committed is available. Anything only on your machine is not.

| Config | Available in cloud? |
|--------|---------------------|
| Repo's `CLAUDE.md` | Yes |
| Repo's `.claude/settings.json` | Yes |
| Repo's `.mcp.json` | Yes |
| Repo's `.claude/skills/`, `agents/`, `commands/`, `rules/` | Yes |
| Plugins declared in repo's `.claude/settings.json` | Yes (installed at session start from the marketplace you declared) |
| User-level `~/.claude/CLAUDE.md` | **No** |
| Plugins enabled only in user settings | **No** |
| MCP servers added with `claude mcp add` (user scope) | **No** |
| Static API tokens / credentials | **No dedicated secrets store** - use env vars |
| Interactive auth (AWS SSO, etc.) | **No** - browser-based auth can't run in cloud |

**Key rule:** if config is in `~/.claude/`, it doesn't reach the cloud. To use it in routines, commit it to the repo's `.claude/`.

## Managing Environments

| Action | How |
|--------|-----|
| Add | Open the environment selector, click **Add environment**. Fill in name, network access level, env vars, setup script. |
| Edit | Click the settings icon next to the environment name. |
| Archive | Open the environment for editing, click **Archive**. Existing sessions keep running. |
| Set default for `--remote` | Run `/remote-env` in the terminal |

## Environment Variables

`.env` format. One `KEY=value` per line. Do NOT wrap values in quotes - quotes become part of the value.

```
NODE_ENV=development
LOG_LEVEL=debug
DATABASE_URL=postgres://localhost:5432/myapp
SMARTLEAD_API_KEY=sl_xxxx
```

**There is no dedicated secrets store yet.** Env vars and setup scripts are visible to anyone who can edit the environment. If a routine needs secrets, add them as env vars with that visibility in mind.

**Credential rotation:** rotating a key means editing the environment. There's no automatic credential refresh. If a routine's credentials expire, every run will fail until you update them - have the prompt self-check for auth failure on startup so it reports the real problem ("my credentials are bad") rather than misdiagnosing ("the integration is broken").

## Setup Scripts

Bash script that runs as root on Ubuntu 24.04 BEFORE Claude Code launches on a new session. Use it to install dependencies, configure tools, fetch anything not pre-installed.

```bash
#!/bin/bash
apt update && apt install -y gh
npm install -g some-global-tool
```

Key behaviors:

- **Runs only on new sessions, NOT on resumed sessions.** Routines always create new sessions, so this isn't an issue for routines - but it matters for interactive cloud sessions.
- **Non-zero exit = session fails to start.** Append `|| true` to non-critical commands.
- **Needs network access** to reach registries. Default **Trusted** network level covers npm, PyPI, RubyGems, crates.io. **None** will break install scripts.

## Setup Scripts vs SessionStart Hooks

Both run at session start. Different use cases.

|  | Setup script | SessionStart hook |
|--|--------------|-------------------|
| Attached to | The cloud environment | The repository |
| Configured in | Cloud environment UI | `.claude/settings.json` in your repo |
| Runs in | Cloud only | Both cloud and local |
| On resume? | No (new sessions only) | Yes |

Rule of thumb:

- **Setup script**: installs things the cloud VM is missing that your laptop has (language runtimes, CLI tools like `gh`)
- **SessionStart hook**: project-level setup that should run everywhere (npm install, pip install, etc.)

To install dependencies only in the cloud, use a SessionStart hook with a `CLAUDE_CODE_REMOTE` check:

```bash
#!/bin/bash
if [ "$CLAUDE_CODE_REMOTE" != "true" ]; then
  exit 0
fi
npm install
pip install -r requirements.txt
```

## Installed Tools

Cloud sessions come with common tools pre-installed:

| Category | Included |
|----------|----------|
| Python | 3.x with pip, poetry, uv, black, mypy, pytest, ruff |
| Node.js | 20, 21, 22 via nvm, with npm, yarn, pnpm, bun, eslint, prettier |
| Ruby | 3.1, 3.2, 3.3 with gem, bundler, rbenv |
| PHP | 8.4 with Composer |
| Java | OpenJDK 21 with Maven, Gradle |
| Go | latest stable with module support |
| Rust | rustc and cargo |
| C/C++ | GCC, Clang, cmake, ninja, conan |
| Docker | docker, dockerd, docker compose |
| Databases | PostgreSQL 16, Redis 7.0 (NOT running by default - start via setup script or prompt) |
| Utilities | git, jq, yq, ripgrep, tmux, vim, nano |

**Not pre-installed:** `gh` CLI (use `apt install -y gh` in setup script if needed). Built-in GitHub tools handle most PR/issue ops without `gh`.

**Known issues:** Bun has proxy compatibility issues for package fetching. Prefer npm/pnpm/yarn for cloud installs.

To check exact versions, ask Claude to run `check-tools` (only exists in cloud).

## Network Access

Controls outbound connections. Each environment picks one level.

| Level | Access |
|-------|--------|
| **None** | No outbound network |
| **Trusted** (default) | Allowlisted domains: package registries, GitHub, cloud SDKs |
| **Full** | Any domain |
| **Custom** | Your own allowlist, optionally including the Trusted defaults |

For custom allowlists, enter one domain per line. Use `*.` for wildcard subdomains:

```
api.example.com
*.internal.example.com
registry.example.com
```

GitHub operations use a separate proxy regardless of this setting - cloning and pushing always work.

### Default Trusted domains

When using **Trusted**, these are allowed by default (not exhaustive):

- Anthropic: api.anthropic.com, docs.claude.com, platform.claude.com, code.claude.com, claude.ai
- Version control: github.com
- Package registries: npm, PyPI, RubyGems, crates.io, and more

If a routine needs to call your own APIs or third-party services, either add them to a Custom allowlist or use Full access.

## Resource Limits

Each cloud session runs with approximate ceilings (may change):

- 4 vCPUs
- 16 GB RAM
- 30 GB disk

Large builds or memory-intensive tests may fail. For workloads beyond these limits, use Remote Control to run Claude Code on your own hardware instead of in Anthropic's cloud.

## Scoping Environments to Routines

Best practice: each routine should use an environment with only the credentials and network access it actually needs.

- Don't share one "all secrets" environment across routines
- Don't set network access to Full if Trusted + a couple custom domains would work
- Don't include env vars a routine doesn't read
- Rotate credentials periodically

Environments are shared - a credential in the "production" environment is visible to every routine using that environment. Plan accordingly.
