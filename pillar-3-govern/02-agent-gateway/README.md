# Agent Gateway & Least-Privilege Governance

**One line:** Agent Gateway is the checkpoint every agent tool/model call passes through, where policy decides what is allowed and everything is logged.

## Why It Matters in GEAP
Prompt-level rules ("please don't delete things") are suggestions. A gateway is *enforcement* outside the model's control, so even a confused or prompt-injected agent cannot exceed its permissions.

## How It Works (Simple Mental Model)
1. Agents route outbound calls (tools, MCP servers, other agents) **through the gateway**.
2. Gateway **authenticates** the caller (agent identity).
3. It evaluates **policy**: is this identity allowed to call this tool with these arguments?
4. It **allows or blocks**, and writes an **audit log** either way.

```
Agent --> Agent Gateway --[policy check]--> MCP server / tool
              |                 deny -> 403 + audit log
              +--> Cloud Logging (who, what, when, decision)
```

Illustrative policy (schema is illustrative; use the current GEAP policy format):
```yaml
policy: k8s-investigator-readonly
principal: spiffe://<TRUST_DOMAIN>/agent/k8s_investigator
rules:
  - allow: [list_pods, describe_pod, get_events, get_pod_logs]
  - deny:  [delete_pod, exec_in_pod, scale_deployment, get_secret]
default: deny
```

## Key Terms & Concepts
- **Least privilege:** Only the minimum access needed.
- **Policy enforcement point:** Where decisions are applied (the gateway).
- **Default deny:** Anything not explicitly allowed is blocked.
- **Audit log:** Immutable record of decisions.
- **Egress control:** Governing what the agent may reach outbound.

## Common Mistakes / Gotchas
- Default-allow with a deny list of "bad" tools. You'll always miss one.
- Agent can bypass the gateway through direct network paths. Restrict egress.
- Policies written but never tested with a deliberate denied call.
- Relying on the system prompt as the only guardrail.
- No alerting on repeated denials (a sign of injection or misconfiguration).

## Quick Self-Check
1. Why is the gateway stronger than a prompt rule?
2. What does "default deny" mean?
3. How would you prove the gateway is really blocking?

<details>
<summary>Show answers</summary>

1. It enforces policy outside the model, so a confused or prompt-injected agent still can't exceed its permissions. A prompt rule is only a suggestion.
2. Anything not explicitly allowed is blocked.
3. Deliberately send a forbidden tool call, confirm it is denied, and see the DENY entry in the gateway audit log.

</details>
