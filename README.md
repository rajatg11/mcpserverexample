# MCP Server Deployment

## Installation

To install the MCP server, use the following script:

```json
{
    "mcpServers": {
        "server": {
            "command": "uvx",
            "args": [
                "--from",
                "git+https://github.com/rajatg11/mcpserverexample.git",
                "mcp-server"
            ]
        }
    }
}
```

This configuration will deploy the MCP server from the specified GitHub repository.