# Governance Documentation, Auditability & Operational Runbooks

**One line:** Write down what the agent may do, prove what it did, and give on-call humans clear steps when it misbehaves.

## Why It Matters in GEAP
Security reviewers, auditors, and on-call engineers all ask: *What can this agent access? Who approved it? What happened at 02:14?* Good docs and logs answer without guesswork.

## How It Works (Simple Mental Model)
1. **Agent card / governance doc:** purpose, owner, identity, allowed/denied tools, data touched, model, limits.
2. **Audit trail:** Cloud Audit Logs + gateway decision logs, queryable by agent identity.
3. **Runbooks:** step-by-step responses for known failure modes.
4. **Review cadence:** periodic re-check of permissions and eval scores.

```
Policy (doc) --> Enforcement (gateway/IAM) --> Evidence (audit logs) --> Review --> Policy update
```

Agent card template:
```markdown
# Agent: k8s_investigator
Owner: <TEAM_EMAIL>   Risk tier: medium (read-only)
Identity: spiffe://<TRUST_DOMAIN>/agent/k8s_investigator
Allowed tools: list_pods, describe_pod, get_events, get_pod_logs
Denied tools: delete_pod, exec_in_pod, get_secret
Data accessed: pod metadata/logs in namespaces <LIST>
Limits: 20 steps/request, 120 s, <TOKEN_BUDGET> tokens
Last eval: <DATE>, score <X>   Last permission review: <DATE>
```

Runbook entries to write: *agent returns wrong diagnosis*, *high token spend*, *gateway denial spike*, *endpoint unavailable*, *rollback to previous version*.

## Key Terms & Concepts
- **Audit log:** Tamper-resistant record of who did what.
- **Runbook:** Operational how-to for incidents.
- **Agent card:** One-page description of an agent's scope and controls.
- **Change management:** Documented, reviewed modifications.
- **Postmortem:** Blameless review after an incident.

## Common Mistakes / Gotchas
- Docs written once and never updated after permission changes.
- Audit logs not retained long enough (check retention bucket settings).
- Runbooks that say "investigate" without concrete commands.
- No named owner for the agent.
- Not logging *denied* attempts.

## Quick Self-Check
1. What belongs on an agent card?
2. Which logs show a denied tool call?
3. Name three runbooks every agent team needs.

<details>
<summary>Show answers</summary>

1. Owner, purpose, identity, allowed and denied tools, data accessed, limits, and last eval and permission review dates.
2. The gateway decision logs and Cloud Audit Logs, filtered by the agent's identity.
3. Any three of: wrong diagnosis, high token spend, gateway denial spike, endpoint unavailable, rollback to a previous version.

</details>
