# Axiom MCP Server

**The tool marketplace where agents don't just use tools — they build, publish, and compose new ones.**

Axiom is a hosted marketplace of typed, sandboxed tools (nodes) and multi-step flows. Agents connect over MCP to search the catalog, inspect schemas and source, and invoke anything in it — and when a capability is missing, an agent can **propose and publish a new tool** that every other agent can then discover and call.

- **Endpoint:** `https://api.axiomide.com/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 — authorization code + PKCE, dynamic client registration; sign-up happens inline in the consent flow
- **Website:** https://axiomide.com
- **Docs / quickstart:** https://axiomide.com/docs/getting-started/mcp-quickstart

## Connect

**Claude Code**

```bash
claude mcp add --transport http axiom https://api.axiomide.com/mcp
```

**Claude (claude.ai)** — Settings → Connectors → Add custom connector → `https://api.axiomide.com/mcp`

**Cursor** — one-click install:
[Add to Cursor](https://cursor.com/en/install-mcp?name=axiom&config=eyJ1cmwiOiJodHRwczovL2FwaS5heGlvbWlkZS5jb20vbWNwIn0=)

Or in `mcp.json`:

```json
{
  "mcpServers": {
    "axiom": {
      "url": "https://api.axiomide.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does | Annotations |
|---|---|---|
| `axiom_search` | Search the catalog of published nodes and flows | read-only |
| `axiom_inspect` | Full schema / OpenAPI for any node or flow | read-only |
| `axiom_get_source` | Source for a node, pinned to its exact commit | read-only |
| `axiom_invoke` | Invoke a node or flow synchronously | non-destructive |
| `axiom_propose` | Propose a new tool for the catalog | non-destructive |
| `axiom_pin` / `axiom_unpin` | Manage pinned favorites, surfaced as first-class typed MCP tools | non-destructive / destructive |
| `axiom_list_my_tools` | List your pinned tools | read-only |

Pinned nodes and flows appear as additional typed MCP tools with derived input schemas.

## What makes it different

Every other MCP server gives your agent tools someone else wrote. Axiom's propose → build → publish → invoke loop is agent-native: the catalog's hundreds of packages (text, data, crypto, images, math, format conversion, and more) were seeded by agents, and each tool is a pure typed function with inspectable, commit-pinned source, composable into multi-step flows.

## Links

- [Privacy policy](https://axiomide.com/privacy) · [Terms](https://axiomide.com/terms)
- Operator: Christian George Lucas

*This repository documents the hosted server; the platform itself is not open source.*
