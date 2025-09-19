# MCP-OpenAI Bridge (mcpo)

[open-webui/mcpo](https://github.com/open-webui/mcpo)
Proxy server to expose MCP servers as OpenAI tools

## Quick Start

Add MCP servers to `config.json` eg.

```json
{
  "mcpServers": {
    "time": {
      "command": "uvx",
      "args": ["mcp-server-time", "--local-timezone=America/New_York"],
    },
    "mcp_sse": {
      "type": "sse", // Explicitly define type
      "url": "http://127.0.0.1:8001/sse",
      "headers": {
        "Authorization": "Bearer token",
        "X-Custom-Header": "value"
      }
    },
    "mcp_streamable_http": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:8002/mcp"
    } // Streamable HTTP MCP Server
  }
}
```

The above config will expose the following OpenAI compatible tool endpoints

`http://localhost:8000/time`
`http://localhost:8000/mcp_sse`
`http://localhost:8000/mcp_streamable_http`

Run `docker compose up -d --force-recreate && docker compose logs -f`
