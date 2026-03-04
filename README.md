# Integrate Freee MCP Server

This repository contains the integration setup and documentation for using the Freee MCP Server with Claude.

## Overview

The Freee MCP Server enables AI agents to interact with Freee APIs, supporting approximately 270 operations across:
- Accounting
- HR Management
- Invoicing
- Time Management
- Sales

## Prerequisites

- Node.js (with npm)
- Freee API credentials (OAuth 2.0)

## Installation

```bash
npm install freee-mcp
```

## Configuration

Set up Claude Desktop to use the Freee MCP Server by configuring `~/.claude/desktop/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "freee-mcp": {
      "command": "npx",
      "args": ["freee-mcp"],
      "env": {
        "FREEE_CLIENT_ID": "your_client_id",
        "FREEE_CLIENT_SECRET": "your_client_secret"
      }
    }
  }
}
```

## References

- [GitHub - freee/freee-mcp](https://github.com/freee/freee-mcp)
- [Freee Developer Portal](https://developer.freee.jp/)

## License

See LICENSE file for details.
