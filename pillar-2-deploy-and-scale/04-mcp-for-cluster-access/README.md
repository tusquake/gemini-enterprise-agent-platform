# Model Context Protocol (MCP) for Secure Cluster & Tool Access

**One line:** MCP is an open standard that lets agents discover and call tools served by a separate, controlled server, instead of embedding tool code (and credentials) in the agent.

## Why It Matters in GEAP
Putting cluster credentials inside the agent means every agent copy holds powerful access. With MCP, the *tool server* holds the access, enforces limits, and can be shared by many agents, giving one place to audit and govern.

## How It Works (Simple Mental Model)
1. An **MCP server** exposes tools (`list_pods`, `get_logs`) with schemas.
2. The agent (an **MCP client**) connects, **discovers** the tool list, and calls tools by name.
3. The server authenticates the caller, runs the action with *its own* narrow permissions, returns results.
4. Agent Gateway (Pillar 3) can sit in between to allow/deny tool calls.

```
Agent (MCP client) --> [Agent Gateway] --> MCP Server --> Kubernetes API
                                           (read-only RBAC, logging)
```

Connecting in ADK (sketch):
```python
from google.adk.tools.mcp_tool.mcp_toolset import McpToolset, StreamableHTTPConnectionParams

k8s_tools = McpToolset(
    connection_params=StreamableHTTPConnectionParams(url="https://<MCP_SERVER_URL>/mcp"),
    tool_filter=["list_pods", "describe_pod", "get_events", "get_pod_logs"],  # allowlist
)
```

## Key Terms & Concepts
- **MCP server / client:** Tool provider / tool consumer.
- **Transport:** stdio (local process) or streamable HTTP (remote).
- **Tool discovery:** Client asks the server what tools exist.
- **Tool filter:** Client-side allowlist of exposed tools.
- **Least privilege:** Server's Kubernetes identity gets only read verbs.

## Common Mistakes / Gotchas
- Exposing every server tool to the agent. Filter to what's needed.
- Unauthenticated remote MCP servers. Require IAM/OIDC tokens.
- Third-party MCP servers run without review: treat them as untrusted code with network access.
- Returning secrets or huge payloads from tools.
- Tool descriptions from untrusted servers can contain prompt-injection text.

## Quick Self-Check
1. Where do cluster credentials live in an MCP design?
2. What does `tool_filter` do?
3. Why can a remote MCP server be a prompt-injection risk?

<details>
<summary>Show answers</summary>

1. On the MCP server, with its own narrow read-only identity. The agent holds none.
2. It limits which of the server's tools the agent can see and use (an allowlist).
3. Its tool descriptions and outputs flow into the model's context and can contain hidden instructions.

</details>
