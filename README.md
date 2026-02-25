# OpenCode Artifacts for Python Projects

Reusable [OpenCode](https://opencode.ai) configuration, agents, commands, and skills for Python application development. Works with Dagster, Solara, Streamlit, FastAPI, and general Python projects.

Instructs AI coding agents with conservative permissions, test-driven development, and good Python hygiene. Designed to work well with both strong and weaker models.

## What's Included

| Category | Path | Description |
|----------|------|-------------|
| Config | `opencode.json` | Model, MCP servers, conservative bash/git permissions, privacy settings |
| Instructions | `AGENTS.md` | Code standards, TDD, safety boundaries, dependency management |
| Agents | `.opencode/agents/` | Code reviewer, security auditor, documentation writer, debugger |
| Commands | `.opencode/commands/` | `/review`, `/test`, `/refactor`, `/debug`, `/explain`, `/commit` |
| Skills | `.opencode/skills/` | Git conventions, review checklist, debugging methodology, project onboarding |

## Adding to Your Project

Copy three things into your **project root** (alongside `src/`, `tests/`, `requirements.txt`):

```bash
cd /path/to/your-python-project

cp /path/to/this-repo/opencode.json .
cp /path/to/this-repo/AGENTS.md .
cp -r /path/to/this-repo/.opencode .
```

Your project should look like this:

```
your-project/
├── src/
├── tests/
├── requirements.in
├── requirements.txt
├── AGENTS.md             # OpenCode instructions
├── opencode.json         # OpenCode config
└── .opencode/            # Agents, commands, skills
    ├── agents/
    ├── commands/
    └── skills/
```

Commit all three to version control so your team shares the same agent configuration.

## Customizing

### AGENTS.md

Edit `AGENTS.md` in your project root to match your project:

1. Replace the project description at the top
2. Update the project structure diagram
3. Adjust Build & Test commands for your framework:

**Dagster:** `dagster dev`, `pytest tests/`
**Streamlit:** `streamlit run src/app.py`, `pytest tests/`
**Solara:** `solara run src/app.py`, `pytest tests/`
**FastAPI:** `uvicorn src.main:app --reload`, `pytest tests/`

You can also run `/init` inside OpenCode to auto-generate project-specific details.

### Model

Edit `model` in `opencode.json`. Run `opencode models` to see options:

```jsonc
"model": "anthropic/claude-sonnet-4-20250514"   // Default
"model": "anthropic/claude-haiku-4-20250514"    // Faster, cheaper
"model": "openai/gpt-4o"                       // OpenAI alternative
```

## MCP Servers

Three MCP servers are included and enabled. They give the agent access to documentation, browser automation, and browser debugging. All work alongside your Python application.

| Server | Purpose |
|--------|---------|
| **Context7** | Up-to-date library documentation. Agent uses it automatically or when you say "use context7". |
| **Playwright** | Browser automation — clicking, filling forms, navigating pages. For testing UI. |
| **Chrome DevTools** | Browser debugging — network analysis, console logs, screenshots, performance profiling. |

Playwright and Chrome DevTools require Node.js. To disable any server, set `"enabled": false` in `opencode.json`.

## Security and Privacy

All telemetry and data collection are disabled by default:

| Setting | What it prevents |
|---------|-----------------|
| `"autoupdate": false` | No network check for updates on startup |
| `"share": "disabled"` | No sessions uploaded to the internet |
| `--no-usage-statistics` | Chrome DevTools does not send tool usage data to Google |
| `--no-performance-crux` | Chrome DevTools does not send page URLs to Google's CrUX API |

Playwright has no telemetry to disable.

The browser MCPs (Playwright, Chrome DevTools) **can browse the internet freely** — only background telemetry is suppressed. The agent can navigate to any website for testing or research.

To re-enable auto-update or sharing, change the values in `opencode.json`:

```jsonc
"autoupdate": true       // Check for updates on startup
"share": "manual"        // Allow manual sharing via /share command
```

## Permissions

Conservative defaults: **read-only operations are allowed, anything that modifies state requires confirmation**.

| Action | Permission |
|--------|-----------|
| Read files, search, grep | `allow` |
| Run linters and tests (`pytest`, `ruff`, `mypy`) | `allow` |
| Read-only git (`status`, `diff`, `log`, `show`, `blame`) | `allow` |
| Edit source and test files | `allow` |
| Git write operations (`commit`, `push`, `reset`, `checkout`) | `ask` |
| Package management (`pip install`, `pip-compile`, `uv`) | `ask` |
| Destructive commands (`rm`, `mv`, `rmdir`) | `ask` |
| Everything else | `ask` |

Adjust in the `permission.bash` section of `opencode.json`. See [OpenCode Permissions docs](https://opencode.ai/docs/permissions/).

## Agents, Commands, and Skills

### Agents

Invoke with `@name` in your prompt:

| Agent | Mode | Purpose |
|-------|------|---------|
| `code-reviewer` | read-only | Correctness, security, performance, Python best practices |
| `security-auditor` | read-only | Injection, deserialization, secrets, dependencies |
| `documentation` | no bash | Docstrings, READMEs, guides (Google style) |
| `debugger` | read + diagnostics | Bugs via pytest, git history, tracing |

### Commands

| Command | Description |
|---------|-------------|
| `/review` | Review uncommitted changes or a specific file |
| `/test` | Run pytest, analyze failures, follow TDD |
| `/refactor` | Refactor while preserving behavior |
| `/debug` | Systematically investigate a bug |
| `/explain` | Explain how part of the codebase works |
| `/commit` | Generate a conventional commit message |

### Skills

Loaded on-demand by agents:

| Skill | Description |
|-------|-------------|
| `git-conventions` | Conventional commits, branching, PRs |
| `code-review-checklist` | Python review checklist (types, security, performance) |
| `systematic-debugging` | Step-by-step debugging methodology |
| `project-setup` | Onboarding to a new Python project |
| `dagster` | Dagster assets, resources, sensors, partitions |
| `streamlit` | Streamlit execution model, state, caching, multipage |
| `solara` | Solara components, layout, routing, testing |
| `solara-hooks` | Solara hooks reference (use_state, use_reactive, etc.) |
| `solara-threading` | Background tasks (use_task, @task) |
| `solara-caching` | Memoization and caching patterns |
