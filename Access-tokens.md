# Access Tokens

Access tokens authenticate external tools — the CLI, Figma plugin, and MCP integration — against a specific project. They are separate from your web login and are scoped to a single project.

## Token Permissions

| Permission | What it allows |
|-----------|---------------|
| **Read** | Export files, pull translations, fetch language list |
| **Write** | Everything in Read, plus push/create translations and keys |

Choose the minimum permission needed for each integration. Use read-only tokens for CI/CD export pipelines.

## Creating an Access Token

1. Select your project on the dashboard

2. Go to the **Info** tab

3. Scroll to the **Access Tokens** section

4. Click **Create token**

5. Select permission: **Read** or **Write**

6. Optionally set an expiration date

7. Click **Generate** — copy the token value immediately, it is not shown again

## Using the Token

Pass the token in the `Access-Token` HTTP header:

```
Access-Token: <your-token>
```

Each integration handles this automatically when you configure it:

- **CLI** — set via `strings config set token <value>` or the config file
- **Figma plugin** — enter in the plugin settings panel
- **MCP** — set in the IDE MCP server configuration

See the relevant guide for setup details:
- [CLI integration](CLI-integration)
- [Figma plugin](Figma-plugin)
- [MCP integration](MCP-integration)

## Revoking a Token

1. Go to **Info** → **Access Tokens**
2. Click **Delete** next to the token
3. The token is invalidated immediately

---

**See also:** [Roles and permissions](Roles-and-permissions) — role-based access for web users
