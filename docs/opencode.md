# Using these plugins from OpenCode

These plugins are remote MCP servers, so OpenCode can reach them with an mcp block in opencode.json and no local process or SDK. The server URLs are listed in the README table.

## Add a server

```json
{
  "mcp": {
    "website-checks": {
      "type": "remote",
      "url": "https://redcenterstudio.com/api/tools/mcp",
      "enabled": true
    }
  }
}
```

Repeat this block for each server listed in the README table.

## Authentication

The servers on `mcp.redcenterstudio.com` start an OAuth browser sign-in on first connect and cache the token. The `redcenterstudio.com/api/webdesk/mcp` server expects an `Authorization` header with an API key read from the environment using OpenCode's `{env:WEBDESK_API_KEY}` syntax.

## Links

The full list of servers is in https://github.com/Red-Center-Studio/red-center-studio-plugin
