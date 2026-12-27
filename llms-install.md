# Installing Kitfold MCP Server in Cline

This is a remote Streamable HTTP MCP server hosted at `https://mcp.kitfold.dev/mcp`. No local build, npm install, or Python environment is required.

## Step 1: Add the MCP server entry

Add the following entry inside `mcpServers` in Cline's `cline_mcp_settings.json`:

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

## Step 2: Optional free API key

`extract_design`, `search_templates`, `get_access`, and the `Ribbon Press` starter work immediately without a key.

If the user wants access to all 3 complete free templates (`Ribbon Press`, `Emerald Base`, `Spark Bar`) or purchased templates, ask them to copy their personal key from `https://kitfold.dev/docs/mcp#key` and add the `headers` field:

```json
{
  "mcpServers": {
    "kitfold": {
      "url": "https://mcp.kitfold.dev/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer <USER_KITFOLD_API_KEY>"
      }
    }
  }
}
```

## Step 3: Verify the connection

Call `get_access` or `search_templates` (no key required) to verify the remote server responds cleanly.
