# MCP Integration

The Model Context Protocol (MCP) integration lets IDEs like Claude Code, Cursor, and VS Code interact with StringsRepository natively. You can browse keys, create new ones, update translations, and avoid duplicates without leaving your editor.

## Prerequisites

- An [access token](Access-tokens) with **write** permission
- One of:
  - The [CLI tool](CLI-integration) installed (for stdio/proxy mode)
  - Direct HTTP access to the server (for HTTP MCP mode)

## Configuration

### HTTP MCP mode (recommended)

Add the server directly to your IDE's MCP configuration. No CLI required.

**Claude Code** (`~/.claude/claude_desktop_config.json` or project `.mcp.json`):

```json
{
  "mcpServers": {
    "strings-repository": {
      "type": "http",
      "url": "https://your-server.com/api/mcp",
      "headers": {
        "Access-Token": "<your-access-token>"
      }
    }
  }
}
```

**Cursor / VS Code** — use the same JSON structure in your IDE's MCP settings panel.

### stdio/proxy mode (via CLI)

If direct HTTP is not available, use the CLI as a proxy:

```json
{
  "mcpServers": {
    "strings-repository": {
      "type": "stdio",
      "command": "strings",
      "args": ["mcp"],
      "env": {
        "STRINGS_TOKEN": "<your-access-token>",
        "STRINGS_URL": "https://your-server.com"
      }
    }
  }
}
```

## Available MCP Tools

| Tool | Description |
|------|-------------|
| `get_project` | Get project info for the configured token |
| `get_languages` | List all language codes in the project |
| `list_tokens` | Search localization keys by name or text |
| `get_token` | Fetch a key with all its translations |
| `create_token` | Create a new localization key |
| `set_translation` | Create or update a translation for a key |
| `search_similar_tokens` | Find existing keys similar to a given text (avoids duplicates) |
| `suggest_token_key` | Generate a key name following the project's naming conventions |
| `get_token_naming_patterns` | Analyze the project's existing key naming patterns |
| `batch_create_tokens` | Bulk-create keys with their translations in one call |

## Typical IDE Workflow

1. Select a hardcoded string in your code
2. Ask Claude / Cursor: *"Create a localization key for this string"*
3. The MCP tools check for duplicates (`search_similar_tokens`), suggest a key name (`suggest_token_key`), and create the key with translations (`batch_create_tokens`)
4. The editor replaces the hardcoded string with the new key

---

**See also:**
- [Access tokens](Access-tokens) — creating tokens for MCP authentication
- [CLI integration](CLI-integration) — CLI setup required for stdio proxy mode
- [Localization keys](Localization-keys) — managing keys in the web UI
