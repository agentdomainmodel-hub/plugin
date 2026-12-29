# adm-hub Plugin

Official plugin connecting AI coding agents to [adm hub](https://agentdomainmodel.com) — the open catalog of [adm (Agent Domain Model)](https://agentdomainmodel.io) Model Bundles.

## What this plugin provides

- **Remote MCP server (`adm-hub`)**: Connects over Streamable HTTP to `https://agentdomainmodel.com/mcp` with no login required. Exposes read-only tools (`hub_search`, `hub_inspect_bundle`, `hub_list_instances`, `hub_read_item`, `hub_guide`) to discover and inspect reviewed Model Bundles.
- **Thin launcher skills**:
  - `adopt-bundle` — evaluates, adopts, and semantically syncs a Model Bundle into a new or existing `adm` domain model.
  - `author-bundle` — structures, verifies, and prepares a shareable Model Bundle for publishing to `adm hub`.

Both skills stay thin by design: they fetch the canonical instructions live from `hub_guide` (falling back to `https://agentdomainmodel.com/skills/<name>/SKILL.md`) so guidance never drifts from the hub.

## Installation

### Claude Code

```bash
claude plugin marketplace add myeongjoon8848/adm-hub-plugin
claude plugin install adm-hub@adm-hub
```

### Antigravity

```bash
agy plugin install https://github.com/myeongjoon8848/adm-hub-plugin
```

### Other MCP clients

Point any Streamable HTTP MCP client directly at `https://agentdomainmodel.com/mcp`, or see [agentdomainmodel.com/agents](https://agentdomainmodel.com/agents) for raw JSON settings and `/llms.txt` URLs.

## Security and scope

- Read-only and unauthenticated: this plugin cannot publish, modify, or run anything on your behalf.
- `adm hub` never executes scripts inside bundles. Always review any scripts or commands a bundle contains before running them locally.
- Using `adm` itself does not require `adm hub`. Learn about the open standard at [agentdomainmodel.io](https://agentdomainmodel.io).

## License

MIT — see [LICENSE](./LICENSE).
