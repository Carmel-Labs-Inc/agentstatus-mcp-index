---
name: agentstatus-houseofkind
description: "Use the public houseofkind.london MCP hosted by AgentStatus. No sign-in."
license: MIT
compatibility: Needs the agentstatus MCP server from this package (Streamable HTTP, no sign-in).
metadata:
  homepage: https://houseofkind.mcp.agentstatus.dev/
---

# houseofkind.london

The server at https://houseofkind.mcp.agentstatus.dev/ is a public MCP. It does not ask for a key.

1. Read the tool list from that server.
2. Call a tool that the list names, with that tool's arguments.
3. Do not invent a tool name.
