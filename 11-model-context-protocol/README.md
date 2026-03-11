# Phase 11: Model Context Protocol (MCP)

Master the emerging standard for AI tool integration.

## What You'll Learn

- [ ] What is MCP?
- [ ] MCP Architecture
- [ ] MCP Host, Server, Client
- [ ] Core Components
- [ ] Building an MCP Server
- [ ] Building an MCP Client
- [ ] Connecting to Local Servers

## Topics

### What is MCP?

Model Context Protocol (MCP) is an open standard for connecting AI assistants to external tools, data sources, and services.

**Benefits:**
- Standardized tool interface
- Works across different AI providers
- Secure and sandboxed execution
- Easy to extend

### MCP Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        MCP HOST                              │
│                   (e.g., Claude Desktop)                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ MCP Client  │  │ MCP Client  │  │ MCP Client  │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         │                │                │                 │
└─────────┼────────────────┼────────────────┼─────────────────┘
          │                │                │
          ▼                ▼                ▼
   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
   │  MCP Server  │ │  MCP Server  │ │  MCP Server  │
   │   (Files)    │ │  (Database)  │ │    (API)     │
   └──────────────┘ └──────────────┘ └──────────────┘
```

### Core Components

#### MCP Host
The AI application that uses MCP (e.g., Claude Desktop, IDE plugins).

#### MCP Client
Connects to MCP servers and manages communication.

#### MCP Server
Exposes tools, resources, and prompts to AI assistants.

### MCP Server Capabilities

1. **Tools**: Functions the AI can call
2. **Resources**: Data the AI can access
3. **Prompts**: Predefined prompt templates

### Building an MCP Server (Python)

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

# Create server
server = Server("my-server")

# Define tools
@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="get_weather",
            description="Get weather for a location",
            inputSchema={
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City name"
                    }
                },
                "required": ["location"]
            }
        ),
        Tool(
            name="calculate",
            description="Perform math calculations",
            inputSchema={
                "type": "object",
                "properties": {
                    "expression": {
                        "type": "string",
                        "description": "Math expression"
                    }
                },
                "required": ["expression"]
            }
        )
    ]

# Handle tool calls
@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "get_weather":
        location = arguments["location"]
        # In real app, call weather API
        return [TextContent(
            type="text",
            text=f"Weather in {location}: 22°C, sunny"
        )]

    elif name == "calculate":
        expression = arguments["expression"]
        result = eval(expression)  # Be careful with eval!
        return [TextContent(
            type="text",
            text=f"Result: {result}"
        )]

    raise ValueError(f"Unknown tool: {name}")

# Run server
async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

### Building an MCP Server (TypeScript)

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server(
  { name: "my-server", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

// List tools
server.setRequestHandler("tools/list", async () => ({
  tools: [
    {
      name: "search",
      description: "Search the web",
      inputSchema: {
        type: "object",
        properties: {
          query: { type: "string" }
        },
        required: ["query"]
      }
    }
  ]
}));

// Handle tool calls
server.setRequestHandler("tools/call", async (request) => {
  const { name, arguments: args } = request.params;

  if (name === "search") {
    return {
      content: [
        { type: "text", text: `Results for: ${args.query}` }
      ]
    };
  }

  throw new Error(`Unknown tool: ${name}`);
});

// Run server
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Connecting to Claude Desktop

Configure in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["/path/to/my_server.py"]
    },
    "node-server": {
      "command": "node",
      "args": ["/path/to/server.js"]
    }
  }
}
```

### MCP Resources

Expose data as readable resources.

```python
from mcp.types import Resource

@server.list_resources()
async def list_resources():
    return [
        Resource(
            uri="file:///docs/readme.md",
            name="README",
            mimeType="text/markdown"
        )
    ]

@server.read_resource()
async def read_resource(uri: str):
    if uri == "file:///docs/readme.md":
        return "# My Documentation\nWelcome!"
    raise ValueError(f"Unknown resource: {uri}")
```

### MCP Prompts

Predefined prompt templates.

```python
from mcp.types import Prompt, PromptArgument

@server.list_prompts()
async def list_prompts():
    return [
        Prompt(
            name="code_review",
            description="Review code for issues",
            arguments=[
                PromptArgument(
                    name="code",
                    description="Code to review",
                    required=True
                )
            ]
        )
    ]

@server.get_prompt()
async def get_prompt(name: str, arguments: dict):
    if name == "code_review":
        return f"Please review this code:\n\n```\n{arguments['code']}\n```"
```

## Exercises

1. **Simple Server**: Build an MCP server with 3 tools
2. **File Server**: Create an MCP server for file operations
3. **API Integration**: Build an MCP server that wraps a REST API

## Resources

- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [MCP SDK (Python)](https://github.com/modelcontextprotocol/python-sdk)
- [MCP SDK (TypeScript)](https://github.com/modelcontextprotocol/typescript-sdk)
- [Claude MCP Docs](https://docs.anthropic.com/claude/docs/mcp)

## Next Phase

Continue to [Phase 12: Development Tools](../12-development-tools/).
