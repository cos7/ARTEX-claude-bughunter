<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX logo" />

# ARTEX · Claude subscription bridge

**ARTEX, with its agents running on your Claude subscription instead of a pay-per-token API key.**

[中文](README.zh.md) · [Bridge guide](docs/claude-oauth.md) · [Sidecar protocol](sidecar/claude-bridge/PROTOCOL.md) · [Upstream ARTEX](https://github.com/BaaRai/ARTEX) · [Install guide](INSTALL.md)

</div>


## What this is

[ARTEX](https://github.com/BaaRai/ARTEX) is a self-hosted pentest platform where a planner breaks
a goal into smaller pieces of work, sandboxed workers run real tools against the target, and every
finding stays tied to the traffic that proves it. Upstream talks to Anthropic or OpenAI-compatible
APIs, or a local Ollama, and an autonomous run burns through a lot of tokens.

This fork lets you point those agents at a Claude subscription instead. It adds a `claude-oauth`
LLM format: each ARTEX role gets its own session in the
[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), which runs the stock Claude
Code CLI with a `claude setup-token` token, so the work counts against your plan's usage windows
rather than an API bill. Tools, sandbox, scope rules, approvals, budgets, compaction and evidence
are upstream's and work exactly as they do there.

Apart from the bridge, this is upstream ARTEX. The fork follows `BaaRai/ARTEX` and keeps its own
diff small so new releases merge without a fight, and upstream's docs apply as written
([architecture](docs/ARCHITECTURE.md), [sandbox](docs/SANDBOX.md), [operations](docs/OPS.md)).

![Bridge deployment view](docs/diagrams/bridge-deployment.svg)

## How the bridge works

- **Go provider + Node sidecar.** `agent/claude_bridge*.go` starts `sidecar/claude-bridge`
  and talks to it over stdio (JSON lines, [protocol v4](sidecar/claude-bridge/PROTOCOL.md)).
  One sidecar serves all sessions; each live session is one Claude Code CLI process.
- **Prompt cache survives.** ARTEX sends the whole conversation on every call. The provider
  remembers what each SDK session has already consumed and forwards only the new user message
  (tool results or text). Compaction, a tool-set change, a resumed run or a desynced session
  opens a new session that replays the history as a transcript.
- **ARTEX's tools only.** Host tools are served to the CLI as an in-process MCP server
  (`mcp__artex__<name>`); the CLI's built-in tools are removed and denied by name. A tool call is
  held open until ARTEX executes it through its usual sandbox and approval gates.
- **Quota-aware, never silently paid.** The CLI's rate-limit events drive a subscription hold.
  At 90% of the limiting window, on a used-up window,
  or once requests start being served from extra usage, no new call starts: workers block at a
  clean checkpoint, the planner pauses, the task timeout stops running, and the task resumes by
  itself after the reset. Subscription work never fails over to another profile.
- **Refusal fallback.** If a safeguard refuses a turn, that conversation moves to
  `claude-opus-5` on the same subscription,
  rebuilt from ARTEX's own history without the refused reply.
- **Usage panel.** The dashboard shows each subscription login's five-hour, weekly and other
  usage windows, read from the rate-limit reports that come with every Claude response.

![One tool-use turn and its continuation](docs/diagrams/claude-bridge-sequence.svg)

> Read Anthropic's [legal and compliance page](https://code.claude.com/docs/en/legal-and-compliance)
> and your plan's terms before using subscription login this way. If in doubt, use an API-key
> profile; the rest of ARTEX works the same with any provider.

## Quick start (Docker)

Requires Docker (Compose v2, buildx) and the Claude Code CLI.

```bash
git clone https://github.com/cos7/ARTEX-claude-bughunter.git
cd ARTEX-claude-bughunter
cp .env.example .env
# .env: POSTGRES_PASSWORD=<password>, ARTEX_RUNNER_TOKEN=<output of: openssl rand -hex 32>
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"
```

Docker Desktop (Windows, macOS): replace `docker compose up -d` with the line below, and pass
the same two `-f` files to every later `docker compose` command.

```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

`docker-compose.ghcr.yml` pulls upstream images without the bridge; build locally as above.

1. Open http://localhost:8787, paste the setup token, set a password.
2. Run `claude setup-token` and copy the token.
3. **System → LLM** → new profile, format **Claude OAuth**, paste the token into
   `CLAUDE_CODE_OAUTH_TOKEN`.
4. **Test connection**, activate the profile or bind it to roles, start a task.

From source: `cd sidecar/claude-bridge && npm ci && npm run build` (Node 22), then [INSTALL.md](INSTALL.md).
Bridge details: [docs/claude-oauth.md](docs/claude-oauth.md).

## What the fork changes

```
sidecar/claude-bridge/       Node sidecar driving the Claude Agent SDK
agent/claude_bridge*.go      claude-oauth provider: sessions, history diff, quota hold, refusal fallback
server/task_llm_wait.go      task waits on a held subscription, auto-resume after reset
server/claude_usage.go       usage panel backend
db/migrations_fork/          the fork's own schema track, applied after upstream's migrations
docs/claude-oauth*.md        user guide, plus design and implementation notes (Chinese)
docs/diagrams/               diagrams, generated by gen_bridge_diagrams.py
```

Fork schema changes live in `db/migrations_fork/` with their own numbering and table
(`fork_schema_migrations`), so they never collide with upstream's migrations.

## Staying in sync with upstream

```bash
git remote add upstream https://github.com/BaaRai/ARTEX.git
git fetch upstream
git merge upstream/main
```

## License

AGPL-3.0, same as upstream. See [LICENSE](LICENSE).
