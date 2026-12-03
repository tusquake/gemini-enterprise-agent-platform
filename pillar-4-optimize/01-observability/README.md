# End-to-End Agent Observability: Cloud Trace, Logging, Monitoring

**One line:** See exactly what the agent did (trace), what it said (logs), and how it's performing over time (metrics).

## Why It Matters in GEAP
Agents fail quietly: wrong tool, slow model call, looping. Without observability you can't answer "why was this answer slow/wrong/expensive?"

## How It Works (Simple Mental Model)
- **Cloud Trace:** one request = one *trace*, made of *spans* (model call, tool call, MCP call). Shows latency per step.
- **Cloud Logging:** structured logs of prompts/outputs/errors (mind PII), searchable by trace ID.
- **Cloud Monitoring:** metrics, dashboards, and alerts (error rate, latency, token usage).

```
Request -> [span: agent] -> [span: gemini call] -> [span: tool: get_pod_logs]
              |                     |                       |
           Trace                  Logs  ------------>  Metrics -> Dashboard -> Alert
```

Useful commands:
```bash
gcloud logging read 'resource.type="aiplatform.googleapis.com/ReasoningEngine" severity>=ERROR' \
  --project <YOUR_PROJECT_ID> --limit 20
gcloud monitoring dashboards list --project <YOUR_PROJECT_ID>
```
*(Resource type names vary by target, e.g. `cloud_run_revision` for Cloud Run. Check the Logs Explorer.)*

## Key Terms & Concepts
- **Trace / span:** Whole request / one timed step.
- **Structured log:** JSON log with fields you can filter.
- **Metric:** Numeric time series (latency, count, tokens).
- **Alert policy:** Condition + notification channel.
- **SLO:** Target such as "95% of investigations finish under 60 s".

## Common Mistakes / Gotchas
- Telemetry not enabled in deployed config, so traces exist locally only.
- Logging full prompts with secrets/PII.
- Dashboards but no alerts (nobody watches dashboards).
- Missing correlation: no trace ID in logs.
- No cost metric alongside latency.

## Quick Self-Check
1. What's the difference between a trace and a log?
2. Which span would reveal a slow tool?
3. Name two alerts worth creating for an agent.

<details>
<summary>Show answers</summary>

1. A trace shows one request as timed steps (spans) across the whole flow. Logs are individual event records with details.
2. The tool-call span (for example `get_pod_logs`), which shows its duration.
3. Any two of: high error rate, high p95 latency, gateway denial spike, token usage or cost spike.

</details>
