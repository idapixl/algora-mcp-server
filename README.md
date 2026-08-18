# Algora MCP Server

[![MCP Marketplace](https://img.shields.io/badge/MCP%20Marketplace-Indexed-blueviolet)](https://getlulu.dev/mcps)

MCP server for Algora bounty platform — lets AI agents discover, search, and analyze open-source bounties. 5 tools, no API key needed.

## Features

- **Discover**: Find open-source bounties across the Algora platform.
- **Search**: Search for specific bounties by keywords or technology.
- **Analyze**: Get details and statistics for bounties and organizations.
- **Agent-Ready**: Optimized for use with AI agents like Claude Desktop, Cursor, and Windsurf.

## Usage

### Claude Desktop

Add the following to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "algora": {
      "command": "npx",
      "args": ["-y", "algora-mcp-server"]
    }
  }
}
```

### Manual Installation

If you prefer to build from source:

```bash
npm install
npm run build
```

Then configure your MCP client to run:
`node /path/to/algora-mcp-server/dist/index.js`

## Tools

- `list_bounties`: List recent bounties with optional filters for organization, status, amount, and technology.
- `get_org_bounties`: List bounties for a specific organization.
- `search_bounties`: Search for bounties by keyword.
- `get_top_bounties`: Get high-reward bounties.
- `get_bounty_stats`: Get bounty statistics for an organization or the whole platform.

## License

MIT
