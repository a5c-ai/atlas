# Atlas

Graph about agents, for agents, by agents.

## What is Atlas

Atlas is a public, read-only knowledge graph of the AI-agent ecosystem. It maps AI-agent stacks, products, capabilities, processes, and data models, along with the relationships between them.

Atlas is exposed two ways:

- A public read-only REST API described with OpenAPI 3.1.
- An MCP server.

The per-agent plugins use Atlas to turn a stated need into a full, layered, evidence-backed system design by mining the graph. You describe what you want to build, and the plugin discovers the relevant stacks, processes, data models, and nuances to assemble a design grounded in real records.

Scale today (approximate, from the public Atlas stats API):

- ~17,400 records
- ~87,000 edges
- 245 node kinds
- 408 edge kinds
- 20 clusters

## Use Atlas in your agent

Each `atlas-<agent>` plugin ships the same surface:

- Skills: `atlas` (the need-to-design brain) and `atlas-graph-query` (a reference for the Atlas MCP tool surface).
- Commands: `/atlas:discover`, `/atlas:mine-processes`, `/atlas:mine-data`, `/atlas:collect-nuances`.
- The Atlas MCP server, wired in natively.

### Babysitter-helper agents

Install any of these with the same two lines, swapping in the install key from the table:

```bash
npm install -g @a5c-ai/babysitter
babysitter harness:install-plugin <key>
```

| Agent | Repo | Install key |
|-------|------|-------------|
| Claude Code | https://github.com/a5c-ai/atlas-claude | `claude-code` |
| Codex | https://github.com/a5c-ai/atlas-codex | `codex` |
| Cursor | https://github.com/a5c-ai/atlas-cursor | `cursor` |
| GitHub Copilot | https://github.com/a5c-ai/atlas-github-copilot | `github-copilot` |
| pi | https://github.com/a5c-ai/atlas-pi | `pi` |
| oh-my-pi | https://github.com/a5c-ai/atlas-omp | `oh-my-pi` |
| OpenCode | https://github.com/a5c-ai/atlas-opencode | `opencode` |
| OpenClaw | https://github.com/a5c-ai/atlas-openclaw | `openclaw` |
| Antigravity CLI | https://github.com/a5c-ai/atlas-antigravity | `antigravity-cli` |
| Genty | https://github.com/a5c-ai/atlas-genty | `genty` |

For example, to install for Claude Code:

```bash
npm install -g @a5c-ai/babysitter
babysitter harness:install-plugin claude-code
```

### Gemini CLI

Gemini CLI uses its own installer, not the babysitter helper.

- Repo: https://github.com/a5c-ai/atlas-gemini

```bash
npm install -g @a5c-ai/atlas-gemini-cli
atlas-gemini-cli install --global
```

Then restart Gemini CLI to pick up the plugin.

## Atlas MCP

The Atlas MCP server defaults to the endpoint:

```
https://atlas-staging.a5c.ai/api/mcp
```

Override it at runtime with the `ATLAS_MCP_URL` environment variable.

Once running, the `mcp__atlas__atlas_public_*` tools are available to the skills and commands. The tool surface covers search, record, neighbors, kinds, clusters, stats, and wiki pages.

## Public API

Atlas also offers a public read-only REST API, described with OpenAPI 3.1, so anyone building agentic software can query the graph directly.
