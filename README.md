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

Installation comes in two shapes: Claude Code installs via a Claude plugin marketplace, and every other agent ships its own npm CLI.

### Claude Code (plugin marketplace)

Claude Code installs Atlas from a Claude plugin marketplace, not from npm:

```bash
claude plugin marketplace add a5c-ai/atlas-claude
claude plugin install --scope user atlas@a5c.ai
```

The marketplace is named `a5c.ai` and the plugin is named `atlas`, which is why the install target is `atlas@a5c.ai`.

- Repo: https://github.com/a5c-ai/atlas-claude

### Every other agent (per-agent npm CLI)

Every other agent ships its own dedicated Atlas npm CLI. They all follow the same two-line shape, swapping in the package and bin from the table:

```bash
npm install -g <package>
<bin> install --global
```

Each bin also supports `<bin> install --workspace [path]` to install into a specific workspace, and `<bin> uninstall` to remove the plugin.

| Agent | Repo | npm package | Install command |
|-------|------|-------------|-----------------|
| Codex | https://github.com/a5c-ai/atlas-codex | `@a5c-ai/atlas-codex` | `atlas-codex install --global` |
| Cursor | https://github.com/a5c-ai/atlas-cursor | `@a5c-ai/atlas-cursor` | `atlas-cursor install --global` |
| Gemini CLI | https://github.com/a5c-ai/atlas-gemini | `@a5c-ai/atlas-gemini-cli` | `atlas-gemini-cli install --global` |
| GitHub Copilot | https://github.com/a5c-ai/atlas-github-copilot | `@a5c-ai/atlas-github` | `atlas-github install --global` |
| pi | https://github.com/a5c-ai/atlas-pi | `@a5c-ai/atlas-pi` | `atlas-pi install --global` |
| oh-my-pi | https://github.com/a5c-ai/atlas-omp | `@a5c-ai/atlas-omp` | `atlas-omp install --global` |
| OpenCode | https://github.com/a5c-ai/atlas-opencode | `@a5c-ai/atlas-opencode` | `atlas-opencode install --global` |
| OpenClaw | https://github.com/a5c-ai/atlas-openclaw | `@a5c-ai/atlas-openclaw` | `atlas-openclaw install --global` |
| Antigravity CLI | https://github.com/a5c-ai/atlas-antigravity | `@a5c-ai/atlas-antigravity-cli` | `atlas-antigravity-cli install --global` |
| Genty | https://github.com/a5c-ai/atlas-genty | `@a5c-ai/atlas-genty` | `atlas-genty install --global` |

For example, to install for Codex:

```bash
npm install -g @a5c-ai/atlas-codex
atlas-codex install --global
```

## Atlas MCP

The Atlas MCP server defaults to the endpoint:

```
https://atlas-staging.a5c.ai/api/mcp
```

Override it at runtime with the `ATLAS_MCP_URL` environment variable.

Once running, the `mcp__atlas__atlas_public_*` tools are available to the skills and commands. The tool surface covers search, record, neighbors, kinds, clusters, stats, and wiki pages.

## Public API

Atlas also offers a public read-only REST API, described with OpenAPI 3.1, so anyone building agentic software can query the graph directly.
