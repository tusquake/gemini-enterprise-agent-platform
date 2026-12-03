# Agent Development Kit (ADK) & ADK Dev UI

**One line:** ADK is Google's framework for structuring agents (instructions, tools, sub-agents, sessions); the Dev UI is a local browser chat/debug console for it.

## Why It Matters in GEAP
A raw loop gets messy fast. ADK gives standard building blocks so agents are testable, evaluable, and deployable to Agent Runtime, Cloud Run, or GKE without rewrites.

## How It Works (Simple Mental Model)
1. Define an **Agent** object: name, model, instruction, tools.
2. Tools are plain Python functions with type hints and docstrings; ADK turns them into tool schemas the model understands.
3. A **Runner** executes the agent and manages the loop, **session** state, and events.
4. The **Dev UI** (`adk web`) shows each event: prompt, tool call, tool result, final answer.

```
 agent.py  (Agent + tools)
     |
 Runner --> Session (state, history)
     |
 adk web  ->  http://localhost:8000  (chat + trace view)
```

Sketch:
```python
from google.adk.agents import Agent

def get_pod_status(namespace: str) -> dict:
    """Return pod names and phases in a namespace."""
    ...

root_agent = Agent(
    name="k8s_investigator",
    model="<GEMINI_MODEL_ID>",
    instruction="You investigate Kubernetes problems. Read-only. Cite evidence.",
    tools=[get_pod_status],
)
```
```bash
adk web      # Dev UI for local testing
```

## Key Terms & Concepts
- **Agent / root_agent:** The configured unit ADK runs.
- **Tool:** Python function exposed to the model; the **docstring is the tool's description**.
- **Session / state:** Per-conversation memory managed by ADK.
- **Event:** One step in the trace (message, tool call, result).
- **Sub-agent:** A specialist agent the root agent can delegate to.
- **Dev UI:** Developer console only. Not authenticated, not scalable, not hardened.

## Common Mistakes / Gotchas
- **Shipping the Dev UI to production.** It has no auth or hardening. Use it only on localhost; deploy via Runtime/Cloud Run/GKE entry points.
- Missing docstrings/type hints -> the model misuses the tool.
- One giant tool that does everything -> hard to allowlist and evaluate. Prefer small, single-purpose tools.
- Hard-coding secrets in agent code.

## Quick Self-Check
1. Why must the Dev UI never be your production endpoint?
2. Where does the model learn what a tool does?
3. What does a Runner manage that the bare loop didn't?

<details>
<summary>Show answers</summary>

1. It has no authentication or hardening and isn't built to scale. Exposing it publicly gives anyone access to your agent.
2. From the tool's docstring and type hints, which ADK turns into the tool schema.
3. Session state and history, event tracking, and the execution loop itself.

</details>
