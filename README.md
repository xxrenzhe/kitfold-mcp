# Kitfold Design System MCP Server

Connect AI coding agents (Cline, Claude Code, Cursor, VS Code, Codex) to [Kitfold](https://kitfold.dev) over remote Streamable HTTP MCP. Give your agent runnable website templates, written design rules (`DESIGN.md`, tokens, spacing, typography, component states), and CSS drift checks—so it stops generating generic landing pages.

Listed in the Official MCP Registry as `dev.kitfold/kitfold` (`v1.5.0`) and on [Glama](https://glama.ai/mcp/connectors/dev.kitfold/kitfold).

## Remote Endpoint

```text
https://mcp.kitfold.dev/mcp
```

- **Transport**: Streamable HTTP (`streamableHttp`)
- **Zero local install**: No binary or package to install locally
- **Try without an API key**: `extract_design`, `search_templates`, `get_access`, and the free `Ribbon Press` starter work immediately with **no Authorization header**
- **Free account key**: Create a free key at [kitfold.dev/docs/mcp#key](https://kitfold.dev/docs/mcp#key) to read **3 complete templates for free** (`Ribbon Press`, `Emerald Base`, `Spark Bar`), plus any paid templates you unlock

## Setup for Cline

Add Kitfold to your Cline MCP settings (`cline_mcp_settings.json`):

### Option A: No API key (works immediately for `extract_design`, `search_templates`, and the free starter)

```json
{
  "mcpServers": {
    "kitfold": {
      "url": "https://mcp.kitfold.dev/mcp",
      "type": "streamableHttp"
    }
  }
}
```

### Option B: With your free Kitfold API key (unlocks 3 complete free templates + purchased templates)

```json
{
  "mcpServers": {
    "kitfold": {
      "url": "https://mcp.kitfold.dev/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer YOUR_KITFOLD_API_KEY"
      }
    }
  }
}
```

## Setup for Claude Code

```bash
claude mcp add --transport http kitfold https://mcp.kitfold.dev/mcp
```

With an optional free key:

```bash
claude mcp add --transport http kitfold https://mcp.kitfold.dev/mcp --header "Authorization: Bearer YOUR_KITFOLD_API_KEY"
```

## Available Tools

| Tool | Auth | What it does |
|---|---|---|
| `extract_design` | Free, no key | Reads a public web page's colors, fonts, spacing, radii, and shadows into `DESIGN.md`, `SKILL.md`, `theme.css`, `tokens.json`, or starter components |
| `search_templates` | Free, no key | Searches Kitfold website templates by site type, look, page type, or name |
| `get_access` | Free, no key | Reports what is free, what is paid, and what your key can read |
| `get_template` | Free key for 3 templates / paid for others | Reads the template guide, design rules, and section map |
| `get_page` | Free key for 3 templates / paid for others | Returns section-by-section runnable page layout at desktop and mobile widths |
| `get_tokens` | Free key for 3 templates / paid for others | Returns colors, typography, spacing, and radii as CSS variables |
| `audit_tokens` | Free key for 3 templates / paid for others | Checks CSS your agent wrote against the template's design tokens to catch drift |

## Links

- Website & Live Brand Preview: [https://kitfold.dev](https://kitfold.dev)
- Full MCP Documentation: [https://kitfold.dev/docs/mcp](https://kitfold.dev/docs/mcp)
- Pricing (3 complete templates free, one-time unlock for others): [https://kitfold.dev/pricing](https://kitfold.dev/pricing)
- Support: `support@kitfold.dev`
