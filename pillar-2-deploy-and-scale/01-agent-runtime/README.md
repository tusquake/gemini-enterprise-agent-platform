# Agent Runtime Architecture & Managed Execution

**One line:** Agent Runtime is Google's managed service that hosts your agent, handling scaling, sessions, identity, and logging so you don't run servers.

## Why It Matters in GEAP
A laptop process can't serve a team. Runtime gives you a production endpoint with autoscaling and built-in integration with sessions, Memory Bank, tracing, and agent identity, with the least ops work.

## How It Works (Simple Mental Model)
1. You **package** your ADK agent (code + dependencies).
2. You **deploy** it; Runtime creates a managed, versioned agent resource.
3. Clients call a **query endpoint** (authenticated via IAM).
4. Runtime spins up instances, runs the loop, stores **session** state, emits **logs/traces**.
5. You roll out new versions by redeploying/updating.

```
Client --(IAM auth)--> Runtime endpoint --> [Agent instance(s)] --> Gemini + Tools
                              |                    |
                         Sessions/Memory      Logs + Traces
```

```bash
agents-cli deploy --target agent-runtime --project <YOUR_PROJECT_ID> --region <REGION>
```
*(Confirm exact flags with `agents-cli deploy --help`.)*

## Key Terms & Concepts
- **Managed execution:** Google operates infrastructure, scaling, patching.
- **Session service:** Stores conversation state across calls.
- **Service account / agent identity:** The identity the deployed agent uses to call other services.
- **Staging bucket:** Cloud Storage location used to upload agent packages.
- **Versioning:** Each deploy yields a new revision you can roll back to.

## Common Mistakes / Gotchas
- Deploying with an over-privileged default service account. Use a dedicated least-privilege identity.
- Forgetting to pin dependency versions -> works locally, breaks deployed.
- Not setting region/staging bucket consistently.
- Testing only locally; deployed behavior differs (network egress, credentials).
- Leaving test agents deployed (cost).

## Quick Self-Check
1. What do you *not* have to operate when using Runtime?
2. Where does conversation state live in a deployed agent?
3. Why use a dedicated service account for the agent?

<details>
<summary>Show answers</summary>

1. Servers, scaling, and patching. Google operates the infrastructure.
2. In the managed session service, not in the agent's local memory.
3. So you can grant it only the permissions it needs and attribute its actions in audit logs.

</details>
