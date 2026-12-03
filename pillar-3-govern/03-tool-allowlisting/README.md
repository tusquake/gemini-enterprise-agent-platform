# Tool Allowlisting / Denylisting & Safe Operational Boundaries

**One line:** Explicitly list the tools an agent may use (approved) and may never use (denied), and add boundaries on how approved tools behave.

## Why It Matters in GEAP
An investigation agent should diagnose, not change production. Allow/deny lists turn "read-only investigator" from a promise into a verifiable control.

## How It Works (Simple Mental Model)
1. **Classify tools by risk:** read-only, reversible write, destructive.
2. **Allow** read-only tools for the investigator; **deny** destructive ones; put risky writes behind **human approval**.
3. Enforce at three layers: tool filter in the agent, gateway policy, Kubernetes RBAC.
4. Add **boundaries**: namespace scope, max log lines, rate limits, redaction.

```
Tool risk:   read-only ----> allow
             reversible ---> allow only with human approval
             destructive --> deny
```

| Tool | Class | Decision |
|---|---|---|
| `list_pods`, `describe_pod`, `get_events`, `get_pod_logs` | read | Approved |
| `restart_deployment` | reversible write | Approval required |
| `delete_pod`, `exec_in_pod`, `get_secret`, `delete_namespace` | destructive/sensitive | Denied |

## Key Terms & Concepts
- **Allowlist:** Only listed tools permitted (preferred).
- **Denylist:** Listed tools blocked (backstop only).
- **Human-in-the-loop:** A person approves risky actions.
- **Scope boundary:** Namespace/resource limits.
- **Redaction:** Masking secrets/PII in tool output.

## Common Mistakes / Gotchas
- Relying only on a denylist.
- Enforcing in only one layer. If the filter is bypassed, nothing else stops it.
- Tools with a generic `run_command(cmd)` parameter. This defeats allowlisting entirely.
- Forgetting data-exfil risk: a "read" tool returning secrets is not safe.
- Never testing denials. Always send a forbidden request and confirm the block.

## Quick Self-Check
1. Why is allowlist safer than denylist?
2. Name the three enforcement layers.
3. Why is a generic shell-exec tool dangerous?

<details>
<summary>Show answers</summary>

1. An allowlist blocks everything you didn't think of; a denylist only blocks what you remembered to list.
2. The tool filter in the agent, the gateway policy, and Kubernetes RBAC.
3. It can run any command, so one tool name hides unlimited capability and allowlisting can no longer restrict it.

</details>
